<!-- kata:agents:base:begin -->
## Shared conventions

This file is the agent-agnostic source of truth (per the
[agents.md](https://agents.md) convention). Codex and Claude Code
(>=2.1.277) read it directly; the `GEMINI.md` file is a thin shim
for tools that don't yet auto-load `AGENTS.md`.
**Edit AGENTS.md, not the shim.**

### Git workflow

- **No direct push to `main`.** Open a PR.
  - Exception: trivial typo / whitespace / docs wording fixes.
- Branch names: `feat/...`, `fix/...`, `chore/...`.
- **PR titles + bodies in English. Commit messages in English.**
  Issues (titles, bodies, comments) and PR review comments too: GitHub
  is a worldwide surface, so everything written there is English in every
  repo, whatever language the task or the conversation was in.
- **Releases are PR-driven and tagging is automatic** — in repos that
  ship a release pipeline. Bump the version in the project's own
  manifest in a `chore/release-vX.Y.Z` PR; on merge to `main` the
  language layer's `auto-tag.yml` detects the bump, pushes the
  `vX.Y.Z` tag, and that tag is what fires `release.yml`. **Do not run
  `git tag` by hand** — the bot tag will collide and the manual push
  fails. The specifics belong to the layers shipping those two
  workflows, which are not the same layer: `kata:agents:rust:*` for
  which file holds the version and for `auto-tag.yml`,
  `kata:agents:rust-{cli,lib}:*` for what `release.yml` builds and
  publishes. A repo with no `auto-tag.yml` has no release pipeline at
  all: nothing tags, and the version field in its manifest may well
  be decoration.

### Pre-merge review

Review happens **before the pull request, on the operator's machine**,
via [magi](https://github.com/yukimemi/magi). This layer no longer
ships PR-side review bots: `claude-review.yml` and `claude.yml` were
removed from it. Their scope was
human-authored PRs — their own job-level `if:` already excluded
`chore/release-*`, `kata-apply/auto`, `apm-bump/auto` and
Renovate / Dependabot — which is exactly the set magi reviews, so
keeping them meant reviewing the same diff twice, a
`CLAUDE_CODE_OAUTH_TOKEN` secret per repository, Actions minutes on
private repos, and one trap that silently cost reviews: a PR editing
either workflow was skipped by `claude-code-action`'s
workflow-validation check and merged with a green check and no
review attached.

**"Removed" is a statement about this template layer, not about
every repo's current state.** Dropping a `[[file]]` entry stops kata
from managing the rendered file — it does not delete it. A repo that
had these workflows before this change keeps `claude-review.yml` /
`claude.yml` (and the `CLAUDE_CODE_OAUTH_TOKEN` secret) under
`.github/workflows/` until someone deletes them by hand, and until
then they still fire on every human-authored PR. Check
`.github/workflows/` before treating a PR as unreviewed-except-magi:
if either file is still there, its comments are a real review, not
noise to ignore.

- **`magi review <branch> --merge none`** runs only the review +
  verification + gate half of magi's graph: nothing competes, no
  implementation, no judging, no vote. That is the mode for
  hand-written work. `magi run "<task>"` is the full competition, for
  work handed over whole. Both end at the same gate.
- **Always pass `--merge none` on a `magi review` you invoke by
  hand.** `[merge] mode` in config defaults to `"pr"` for the queue
  loop (`magi serve` / `magi web`) that drains `magi task add` —
  there, ending in an actual PR is the point. `magi review` run
  directly inherits that same config default when no `--merge` flag
  is given, which would open a PR nobody asked for. `--merge none`
  overrides it for that one invocation and leaves the branch for the
  operator to turn into a PR themselves.
- **Use immediate dispatch for hand-invoked reviews.** Run
  `magi review <branch> --merge none`, then promote its printed task
  ID with `magi task immediate <id>` from another shell if it is
  still queued. `magi review` itself files an urgent task rather
  than accepting an `--immediate` flag. If it has already started,
  leave it running. The owner authorizes immediate mode for these
  reviews: do not wait for the ordinary or urgent concurrency slots.
  Immediate dispatch neither interrupts existing workers nor bypasses
  repository coordination, quota, resource, or merge-approval gates.
- What the loop actually does: each reviewer gets its **own detached
  worktree pinned at the commit under review** (no reviewer can
  perturb the tree, and the fixer never races one); `verify.e2e` runs
  in the branch's worktree and its output is fed to the fixer;
  finding ids (`R2-1-3`) are assigned by magi, not by the agent, so
  the fixer's adoption report can be matched against them; the loop
  is bounded by `review_rounds`; `verify.gate` must exit 0 before any
  merge is attempted.
- **`magi.toml` is repo-owned, not kata-managed.** Point
  `verify.gate` at the exact command CI runs, so a local pass means a
  green PR, and point `verify.e2e` at the invocation that actually
  covers the repo — feature flags included. A gate that differs from
  CI turns a clean magi run into a red PR, which is the one failure
  this arrangement cannot absorb.
- **If you did not run magi, the change was not reviewed, and nothing
  will tell you.** Do not open a PR for a hand-written change before
  `magi review` comes back clean; if you must, say so in the PR body
  and say why. What does *not* count as a substitute: a green CI run
  (it compiles and tests, it does not review), and CodeRabbit's
  silence.
- **CodeRabbit stays installed and is not part of the gate.** It does
  not auto-review repositories under 10 stars — the common case here —
  so treat it as absent unless it posts. When it does post, its
  findings are a real review: address them, reply **in the inline
  thread** with an `@coderabbitai` mention (the review-comment
  *replies* endpoint,
  `gh api repos/<owner>/<repo>/pulls/<N>/comments/<id>/replies -f body=…`),
  and reply even when declining — say why, because a silent skip
  reads as overlooked. A "review limit reached" quota notice carries
  no findings and counts as quiet; re-trigger with
  `@coderabbitai review` when the quota refills if you want a real
  pass.
- **Read the report, not the exit status.** A reviewer seat that
  times out is logged as `WARN agent timed out seat=review-2` and
  then summarised as "raised 0 finding(s)" — indistinguishable from a
  genuinely clean pass in both the summary and `magi stats`. Check
  for timeouts before believing a clean round: a round where half the
  panel never answered is not a clean round.
- **Review artifacts stay local.** magi comments on a pull request
  only when it *stops* landing one. Findings, the fixer's adoption
  report and reviewer precision live in the run directory
  (`magi show`, `magi stats`). When the PR needs a record — a
  non-obvious fix, a finding declined with an argument — paste that
  part into the PR body or a comment yourself.
- With `merge = "pr"`, magi opens the pull request and keeps going:
  watches the checks, reads the review comments (human and bot), runs
  a bounded fix round when either is unhappy, pushes, and asks before
  merging. `land_approval` is on by default and **silence is a
  hold** — nothing merges unanswered. `magi answer` (or the web UI)
  is where it asks. Out of rounds leaves the PR open with a comment
  saying what still fails; `checks: unknown` never merges.
- **Merge gate**: magi's gate green — or CI green for a change magi
  never touched — **and** every review that did post resolved (a
  leftover `claude-review.yml`, CodeRabbit, a human) **and** the
  owner's explicit approval. The irreversible step stays a human
  decision.
- **No review-monitoring poll loop for bots this layer no longer
  ships.** The old loop existed to wait on them. Where a repo still
  has `claude-review.yml` (see above) the old cadence still applies
  until it is deleted; otherwise, after opening a PR wait for CI and
  report the wait state to the owner. When magi is landing the PR
  (`land = true`), magi does the watching.
- Bot-authored PRs (Renovate / Dependabot) need no review pass at
  all: CI green + owner approval.
- **Version-bump-only PRs** — a single `chore/release-vX.Y.Z` branch
  whose entire diff is `[workspace.package].version` /
  `[package].version` plus the matching inter-crate refs and the
  lockfile — likewise. There is nothing in a version bump for a
  reviewer to find, and the release pipeline downstream of merge
  (auto-tag → `release.yml`) is time-sensitive.

### Waiting for magi

A review can take an hour or more. Wait in the background instead of
polling `magi show` / `magi task show`:

- **`magi review` is its own wait.** Run it as a background job with no
  deadline and carry on: it follows the review to the end, prints the
  report and exits. Commit first; it reviews the branch, not
  uncommitted edits.
- **If that job dies or is cut off, do not start the review again.**
  The review goes on without it. Wait for the task ID it printed, then
  read the report with `magi show <run>`, using the `run` from the
  output. Needs magi >= 0.289.0; on an older one, check
  `magi task show <id>` every few minutes instead.

  ```sh
  magi task wait <id> --timeout 7200 --json
  ```

- **Use the same command after `magi task add --json`**, which returns
  at once. It only reads, so it can be stopped and repeated freely.

What `magi task wait` reports:

- **Branch on `status`, not on the exit code.** Every reported status
  exits 0, `timeout` included; an error means the task is unknown or
  its record unreadable.
  - `done`: finished, which is not a verdict. A review can end `done`
    with findings still open, so read the report; for filed work, read
    `pr_state` before calling it merged.
  - `held`, `decision`, `blocked`: it needs somebody. Report it to the
    owner; do not release the task or answer the decision for them.
    Until they act, another wait returns the same status at once.
  - `timeout`: the task goes on. Wait again; after repeated timeouts,
    look at `magi task show <id>`.
  - `outdated`: a newer magi rewrote the task. Wait again with that
    version; the old binary only returns `outdated` again at once.
  - `removed`: deleted while you waited.
- **Always pass `--timeout`.** A few rare holds never end a wait
  without one.
- **Not from inside a magi run.** Its seats are refused, because the
  wait would occupy the slot the awaited task needs.

### Worktree workflow

> **Before your FIRST edit to any file, run `renri add` — NEVER edit the
> main checkout.** Read-only inspection (Read / Grep / Glob) stays on the
> main checkout; the instant you intend to *change* a file, you must
> already be in a worktree. The trap that keeps catching agents: diving
> into a fix the moment the diagnosis lands and editing in place. A
> concurrent agent shares the main checkout — your in-place edits will
> clobber theirs or be clobbered, and in a jj-colocated repo a stray
> working-copy commit entangles unrelated WIP into your branch. If you
> slip and edit in the main checkout, capture the diff first (jj already
> snapshotted it into the working-copy commit, so `jj diff > patch`; for
> git, `git stash` or save a patch — if you got as far as committing on a
> branch, just push it). Then reset the main checkout to pristine main
> (`jj new main@origin`, or `git switch -`), `renri add` a worktree, and
> re-apply the captured diff there.

Use [`renri`](https://github.com/yukimemi/renri) for any
commit-bound change. From the main checkout:

```sh
renri add <branch-name> --from main@origin            # create a worktree (jj-first), off latest upstream main
renri --vcs git add <branch-name> --from origin/main  # force a git worktree, off latest upstream main
renri remove <branch-name> -y --non-interactive  # cleanup after merge (agent-safe; see note)
renri prune                        # GC stale worktrees
```

Read-only inspection can stay on the main checkout.

**Always pass `--from <upstream main>`** (`main@origin` for jj,
`origin/main` for git). Without it, `renri add` forks off the *cwd
worktree's current HEAD* — in a long-lived main checkout that often
lags upstream, so the PR later shows up CONFLICTING against a `main`
that had already moved (e.g. a refactor merged upstream before the
branch was cut), forcing a manual re-port of the whole change.
`renri add` does fetch first, but fetching only updates `main@origin`
— it never moves the checkout's HEAD, so an explicit `--from` is what
guarantees a fresh base.

**Agents / non-interactive shells:** `renri remove` prints a details
panel and waits for a confirmation prompt — without `-y` it **hangs**,
and `--non-interactive` *alone* errors asking for `-y`. Always pass
`-y`, and add `--non-interactive` so a mistyped/omitted name fails
instead of opening a fuzzy picker (the same picker-fallback applies to
`remove` / `cd` / `exec` with no name). Use `-f`/`--force` to remove a
worktree that still has uncommitted changes or conflicts. To sweep
every merged-PR worktree in one shot: `renri remove --merged -y`.

### kata-managed sections

Several files in this repo are managed by `kata apply` from the
[`yukimemi/pj-presets`](https://github.com/yukimemi/pj-presets)
templates — the bytes between `<!-- kata:*:begin -->` and
`<!-- kata:*:end -->` markers, plus the overwrite-always files
listed in `.kata/applied.toml`. **Editing those bytes locally
won't survive the next `kata apply`** — push the change to the
upstream template repo (`yukimemi/pj-base` / `yukimemi/pj-rust` /
…) instead.

The marker scopes are layered, one per applied layer:
`kata:agents:base:*` is this section, and each layer adds its own
(`kata:agents:rust:*`, `kata:agents:rust-cli:*`,
`kata:agents:pnpm:*`, `kata:agents:firebase:*`, …). Which ones apply
*here* is a grep away: `<!-- kata:` in this file.

### This project's own conventions

Everything a layer ships is generic by construction: it describes the
stack the template assumed, not what this repo grew into. **Bytes
outside every marker pair are yours and survive `kata apply`** — so
project-specific conventions belong in a section of their own, outside
the markers (conventionally at the end of the file; if a later layer
appends its block below yours, no matter — kata only ever rewrites
between its own markers). Same mechanism as the `.gitignore` /
`.gitattributes` blocks.

Write those conventions down there rather than leaving them in one
agent's head, in commit archaeology, or in a README the agent will not
read. What earns a line:

- **Any layer default that does not hold here.** A layer states its
  assumption flatly ("Hosting is the primary target", "these rules are
  a placeholder to replace"). When the project has diverged, say so and
  say why — the layer's text keeps asserting the opposite on every
  apply, and an agent that only reads the blocks will act on it.
- **Facts duplicated across files with no compiler in between** — an
  address or a path that appears in code *and* in a rules/config file
  that cannot import it, a timeout that has to stay inside another
  timeout. List every copy, so the next edit finds them all.
- **kata-shipped files this project deleted on purpose**, together with
  the `once_applied = true` line in `.kata/applied.toml` that keeps
  them deleted. Otherwise someone helpfully restores one.
- **Shapes the runtime forces but no tool checks** — an export form a
  platform requires, import specifiers that must (or must not) carry a
  file extension, a directory whose contents are reachable by URL.
- **Invariants that money or access rest on**, naming the file and line
  that actually enforces them.
- **Which language the code speaks versus what a user reads**, when the
  two differ.

A repo whose `AGENTS.md` is nothing but kata blocks is a repo where
every agent re-derives all of that from scratch — and gets the layer
defaults wrong the same way each time.
<!-- kata:agents:base:end -->
<!-- kata:agents:rust:begin -->
### Rust workflow

This repo follows the shared Rust toolchain conventions. The
language-agnostic conventions block above (`kata:agents:base:*`)
covers git workflow, PR review cycle, and worktree usage.

### Build / lint / test

```sh
cargo make check                    # editorconfig-check + fmt --check + clippy + test (the pre-push gate; --locked enforces Cargo.lock)
cargo make setup                    # one-time hook install + apm install
cargo build                         # debug build
cargo build --release               # release build
cargo test                          # tests; add -- --nocapture for stdout
```

`cargo make check` is what `.github/workflows/ci.yml` runs and what
the local pre-push hook calls — anything that passes locally
should pass on CI and vice versa. Don't paper over a failing
clippy by sprinkling `#[allow(clippy::...)]`; fix the underlying
issue or push back on the lint with reasoning.

`cargo make check` runs the integration test binaries one after
another through `cargo test`. A repository whose CI already runs
them under cargo-nextest can opt in locally with
`PJ_RUST_TEST_RUNNER = "nextest"` in its own Makefile.toml `[env]`
(kata leaves `[env]` alone): lib / bin unit tests stay on
`cargo test`, integration tests run in parallel under the
repository's `.config/nextest.toml`, and a machine without
cargo-nextest falls back to `cargo test` with a warning. Don't opt
in where CI runs plain `cargo test`: the local gate has to run the
tests the way CI does.

`PJ_RUST_TEST_RUNNER = "nextest-unit"` goes further: lib / bin /
integration tests all run under nextest
(`kind(lib) | kind(bin) | kind(test)`, empty sets pass, so bin-only
crates work) and examples / benches run once through
`cargo test --examples --benches`. Cargo's `--benches` target selection
can include the lib / bin benchmark harnesses, so unit tests may run
again under Cargo even after nextest has run them. Without cargo-nextest
the task warns and runs `cargo test --locked --all-targets`. Adopt it in
two places that must carry the same value:

1. the repo's Makefile.toml `[env]` (`PJ_RUST_TEST_RUNNER = "nextest-unit"`);
2. `.kata/vars.toml`, top level (`PJ_RUST_TEST_RUNNER = "nextest-unit"`),
   which switches the rendered `ci.yml` test jobs. Unset or any other
   value renders the unchanged plain `cargo test` workflow.

The repo also needs a `ci` profile in `.config/nextest.toml` that writes
JUnit (`[profile.ci.junit]` with `path = "junit.xml"`, giving
`target/nextest/ci/junit.xml`; uploaded as a non-fatal artifact). The
rendered CI runs lib/bin/integration in one nextest run on Linux and
macOS; on Windows it splits into `test-windows-unit` (lib/bin,
examples/benches, doc tests) and three integration-only
`test-windows-shard` jobs, with the required check `test (windows-latest)`
aggregating them (failed, cancelled or skipped parts fail it). Only opt in
when every unit test tolerates one process per test (no shared
process-wide state). A repo with its own hand-maintained CI (not rendered
from this template) must mirror the split manually. Magi ignores the
rendered CI path and maintains its own workflow; do not overwrite it
with the rendered template. Adopt the local runner and the matching
manual CI split together as a separate, synchronized change.

### Toolchain pin

The Rust toolchain is pinned via `rust-toolchain.toml` and the
project compiles with the `stable` channel. Don't introduce
nightly-only features without a real reason; if you do, document
the reason in the relevant module.

### Lint / format policy

`rustfmt.toml` and `clippy.toml` are kata-managed (sourced from
`yukimemi/pj-rust`). Edits to those files in this repo won't
survive the next `kata apply`; if a setting is wrong, push the
fix to `yukimemi/pj-rust` so every Rust project using these templates picks
it up.

### CI workflow

`.github/workflows/ci.yml` is also kata-managed. The source lives
in `yukimemi/pj-rust/.github/workflows/ci.yml.tera` (the
`.tera` suffix keeps GitHub Actions from running the source
itself in pj-rust); each Rust project receives the rendered
`ci.yml` via `kata apply`. Action versions are bumped centrally
by Renovate at `yukimemi/pj-rust` and propagate down on the next
apply, so don't bump them locally — Renovate is configured
(via the kata-distributed `renovate.json`) to ignore
`.github/workflows/ci.yml` and `.github/workflows/release.yml`
in each PJ to avoid the bump→clobber loop.

To install OS-specific build dependencies in CI, commit a composite action
at `.github/actions/setup-build-deps/action.yml` (exact `.yml` path).
Keep per-OS setup in that action, not in the kata-managed workflow.
Jobs that compile, check, or test with Cargo run it after checkout and
toolchain setup, before Cargo runs. Without the file, CI skips the step;
no extra configuration is needed.

### Releasing: version bump PR + auto-tag

Releases are triggered from `main` by a Cargo.toml version
change. `.github/workflows/auto-tag.yml` is kata-managed (source:
`yukimemi/pj-rust/.github/workflows/auto-tag.yml.tera`). It
watches `main` and, whenever a commit lands that changes the
top-level `version = "..."` in `Cargo.toml`, it pushes a matching
`vX.Y.Z` tag — no manual `git tag` step is needed. The tag push
then fires `release.yml`; see `kata:agents:rust-lib:*` or
`kata:agents:rust-cli:*` for what release.yml does in each
crate shape.

Cut a release via a small PR — never `git push` the bump
straight to `main`, even though the base block lists version
bumps as an exception to "no direct push". `auto-tag.yml` only
fires on `main`-branch pushes, so the bump must land via a merge
either way; using a PR also gives CI a chance to gate the
release. Enable automerge so CI green = release start:

```sh
git switch -c chore/release-vX.Y.Z
# Edit `package.version` in Cargo.toml, then:
cargo build                     # let Cargo.lock follow
git commit -am "chore: release vX.Y.Z"
git push -u origin chore/release-vX.Y.Z
gh pr create --fill
gh pr merge --auto --squash --delete-branch
```

Once CI is green the PR auto-merges. `auto-tag.yml` then pushes
`vX.Y.Z`, which fires `release.yml`.

**In a workspace, the version is in more than one place.** A member
that is published and depended on by another member is declared
with both a `path` and a `version` — crates.io needs a
requirement it can resolve for somebody who is not building from
the checkout, so a bare `path` will not do:

```toml
my-core = { path = "crates/my-core", version = "0.4.2" }
```

That literal does not follow `[workspace.package] version`.
Nothing in Cargo makes it, and the release above will not either.

**It fails late and quietly.** `version = "0.4.2"` means `^0.4.2`,
so a stale pin keeps resolving through every *patch* release and
stops only at the first bump that crosses the minor — where
`cargo build` refuses with `candidate versions found which didn't
match`, in the middle of cutting the release. Two repos on these
templates hit exactly this, one of them three releases after its
pins were last correct, and the other had already written the
hazard down in prose and drifted anyway.

So bump the pins in the same commit, keep them in
`[workspace.dependencies]` rather than in each member, and assert
it rather than remembering it. A test is the cheapest place —
`cargo test` already runs in CI, and it needs no toolchain a Rust
workspace does not have. [pj-rust-workspace's
README](https://github.com/yukimemi/pj-rust-workspace#the-internal-version-pin-and-the-check-for-it)
carries one to copy into any member's
`tests/check_versions.rs`: `internal_pins_match_the_workspace_version`
fails when a pin and the workspace version disagree, and
`members_inherit_the_workspace_version` fails when a member writes
its own version or reaches for a sibling by path.

**Repo settings to set once:** enable
`delete_branch_on_merge=true` (Settings → General →
"Automatically delete head branches"). The `--delete-branch`
flag on `gh pr merge --auto` is effectively a no-op — gh
returns as soon as automerge is enabled, so the deletion has to
happen server-side, which requires the repo setting.

**Why `KATA_APPLY_TOKEN`:** GitHub refuses to fire downstream
workflows from tags pushed by the default `GITHUB_TOKEN`, so
`auto-tag.yml` pushes with `KATA_APPLY_TOKEN` (the same PAT
`kata-apply.yml` already uses). Each consumer repo needs a
`KATA_APPLY_TOKEN` secret set; if a version-bump merge silently
doesn't fire `release.yml`, the missing PAT is the first thing
to check.
<!-- kata:agents:rust:end -->

## yaiba specifics

Everything above this line is kata-managed. Everything below is not,
and survives `kata apply` — the base and rust blocks are
`how = "merge-section"`, so only the bytes between their markers are
replaced.

### `main` is protected, and two checks are deliberately not required

`main` requires the eleven gating CI contexts: `check`, `test` and
`clippy` across all three OSes, plus `rustfmt` and
`cargo lockfile in sync`. Until this existed, `gh pr merge --auto` had
nothing to wait for and merged immediately — it reads as "merge when
green" and was in fact "merge now".

Two checks are **excluded on purpose**. Adding either deadlocks the
repo's own automation:

- **`review`** (`claude-review.yml`) has a job-level `if:` that skips
  release bumps, `kata-apply/auto`, `apm-bump/auto`, Renovate/Dependabot
  and drafts. A skipped job never reports its context, and a required
  context that never reports blocks the PR *forever* — precisely on the
  PRs the repo relies on auto-merging, including every release.
- **`coverage`** sets `fail_ci_if_error: false` specifically so a flaky
  Codecov upload can't gate merges. Requiring it would take that back.

Other settings and why: `strict` is **off**, so a merge to `main` doesn't
force every other open PR to update first — with stacked branches that is
pure churn. `enforce_admins` is **off**, leaving an escape hatch when CI
itself is broken. No required reviewers: on a solo repo that would block
every merge, since you cannot approve your own PR.

Nothing pushes to `main` directly — `auto-tag.yml` pushes a *tag*, which
branch protection does not cover, and `kata-apply` / `apm-bump` open PRs.
So the protection costs the automation nothing beyond making its
`--auto` merges honest.

### Building the web UI

The UI is compiled into the binary with `rust-embed`, so a stale or
missing `crates/yaiba-server/web/dist/` ships silently rather than
failing.

- **`web/dist/` is gitignored, and `build.rs` creates it.** Without
  that, `rust-embed` fails on a fresh clone before anything has run
  the frontend build. Don't remove it because the directory "should"
  already exist — on CI it doesn't.
- **`release.yml` greps for `[tasks.web-build]` by name.** Rename the
  task and the release still succeeds, having embedded an empty
  bundle. Keep the name.
- **On Windows, `bun run <script>` swallows vite's stdout** — you get
  `$ vite` and then nothing, whether it worked or not. Call the tool
  directly when you need to see output: `node
  node_modules/vite/bin/vite.js build`, `node
  node_modules/typescript/bin/tsc -b`.
- **Anything that produces a shippable binary depends on `web-build`.**
  That is `release-build` and `install`. A bare `cargo install --path .`
  skips it and installs a working binary serving an empty UI — no error,
  because the missing bundle is exactly the silent case above.
- **`.github/workflows/web.yml` is the only thing that type-checks the
  SPA.** `ci.yml` is Rust-only and `cargo make check` is
  fmt-check + clippy + test + lock-check — neither depends on
  `web-build`, so before this workflow existed a TypeScript error
  passed every green check and only surfaced when `release.yml` built
  the bundle on a tag. It is a sibling workflow because `ci.yml` is
  kata-managed and a local edit there does not survive `kata apply`.
  Two properties of it are load-bearing:
  - **It runs on every PR, unfiltered.** A path-filtered check reports
    forever-pending on PRs that don't touch the path, which makes it
    un-requireable, which leaves it advisory — and `gh pr merge --auto`
    merges straight through an advisory red. yukimemi/kanade shipped
    two binary-less releases (v0.44.27, v0.44.28) that way before
    dropping its own path filter.
  - **The job name is the status-check context.** `web build` is in
    `main`'s required checks; renaming the job un-requires it silently,
    because protection keeps waiting on a context nothing reports.

### A release bumps one line, and a test makes sure that is true

The kata-managed release section above says to edit
`[workspace.package] version` and let `cargo build` follow. That is now
the whole edit, but it was not always: until v0.17.0 the three crates
depended on each other through longhand `path` dependencies that each
carried their own `version` literal, and a release had to bump four
files. They now live in `[workspace.dependencies]` — where the block's
own comment already said version bumps should happen — and the members
say `yaiba-core.workspace = true`.

**The literal cannot go away entirely.** All three crates are published,
and crates.io needs a requirement it can resolve for somebody who is not
building from this checkout, so a `path` alone will not do. What it can
be is *one* place, next to the version it has to agree with.

**The failure mode is silence, not breakage.** `version = "0.16.0"` is
`^0.16.0`, so a stale pin keeps resolving through every patch release and
only stops the first release that moves the minor — v0.17.0 was that
release here, three bumps after the pins were last right, and it failed
with `candidate versions found which didn't match`. So
`crates/yaiba-core/tests/check_versions.rs` asserts the pins equal the
workspace version, and it is a test rather than a script because
`cargo test` already runs in `cargo make check` and in CI. Confirmed both
ways: a patch drift builds clean and fails the test; a minor drift never
reaches the test because cargo refuses to resolve first.

It also refuses a member that writes its own `version` or reaches for a
sibling by `path = "../"`, since both are how the four-file version of
this came about.

**`kanade` has the same shape and is mid-drift** — workspace at 0.45.4,
`kanade-shared` pinned at 0.45.0 — and is green only because it has not
bumped a minor since. Worth porting this test there rather than waiting
for the release that trips over it.

### The binary crate is `yaiba`, not `yaiba-server`

Only the directory carries the suffix, so `-p yaiba-server` fails with
"package ID specification did not match any packages". `cargo make dev`
and `cargo make smoke` both shipped broken for exactly this reason —
neither runs in CI, so nothing caught it.

### The palette is load-bearing

`styles.css` opens with the rule and it is not decorative: cyan is the
blade (cursor, focus, structure), **magenta means critical path and
nothing else**, amber means overdue. A new signal has to earn a colour
or express itself some other way — a hover state that was styled
`--blood` turned out to be invisible on exactly the critical edges it
most needed to mark, and had to become a shape change instead.

Office mode is one variable, not a second stylesheet: `--glow` is `1`
in the dark theme and `0` in the light one, and every shadow is written
`calc(Npx * var(--glow))`. A new glow that hardcodes its blur stays lit
in office mode. Office mode also drops the 刃 from the wordmark and the
tab title — it has to survive a shared screen in a meeting.

Alpha is the other theme trap. A signal fill written for `--void:
#05070d` at 0.12–0.14 washes out to nothing over white (0.14 amber is
`#fef6e0` — the page background to the eye). When a fill *is* the
signal, as the overdue bar's is, office mode needs it re-stated
stronger; the overdue rules at the end of the gantt block are the
pattern to copy.

### The meanings are the rule, the hues are the user's

`gc` opens a panel over the twelve colour slots and every one of them is
editable, which turns the section above from a style guide into an
invariant with a build check behind it (`check-theme.ts`, 96 assertions).
What a user replaces is a *value*; what they cannot touch is what a
colour means, so "magenta is the critical path" survives being made
green — there is still exactly one colour that means critical path.

- **No rule outside the two palette blocks may write a palette colour.**
  `rgba(34, 211, 238, 0.06)` and `rgb(from var(--edge) r g b / 0.06)` are
  the same pixels until somebody moves `--edge`, and then the glow keeps
  the old hue while the thing glowing changes — in one rule out of a
  hundred, invisible in every screenshot of the default theme. 98 of them
  were converted in one pass; the two spellings are
  `rgb(from var(--slot) r g b / a)` for a slot at some alpha and
  `color-mix(in srgb, var(--a) N%, var(--b))` for one lifted into
  another. White and black stay literal and are not slots: white is super
  mode's blown highlight and the sever flash, black is a shadow, and a
  mask needs both as ink.
- **An undeclared `var()` draws something plausible and wrong.** It is
  invalid at computed-value time, so `color` inherits and `background`
  falls back to transparent — which is why `.rowmenu` spent three
  variables (`--fg`, `--fg-dim`, `--sel`) that `:root` has never
  declared, with the lit row showing a border and no fill, and nobody
  noticed. The check now fails on one; the exceptions are the handful
  JavaScript sets inline, each listed with what sets it.
- **Overrides are per *ground*, not per theme.** `:root` carries the
  colours `dark` and `super` share and `:root[data-theme="light"]`
  replaces them, so those are the two things a palette can be attached
  to — and keeping them apart is the only honest answer to the alpha trap
  above. `super` is not a third ground; a third one would mean a second
  copy of the twelve.
- **They are inline properties on `<html>`, so only one ground's may be
  on the element at a time.** Inline outranks every selector, including
  office mode's own block — a leftover neon `--void` would beat it. That
  makes `applyPalette` part of *switching the theme* rather than a
  reaction to it, and it removes as deliberately as it sets.
- **`--glow` is not a slot.** It is the whole of office mode, so a
  palette able to set it could light the neon back up on the one screen
  that has to survive being shared. Loudness lives on `gs`. The check
  asserts both halves: not in `SLOTS`, still `0` in the office block.
- **A preset is ground-tagged, and the built-in is `colors: null`.**
  Spelling the default out would be a second copy of `:root` to keep in
  step; `null` means *clear the overrides*, and the panel highlights it by
  deriving the active preset from the colours rather than remembering a
  name — a remembered name goes stale the moment one slot is nudged,
  which is the common case.

Two bugs the panel itself produced, both found by driving it rather than
by reading it:

- **The palette is applied inside the setter, not from an effect.** The
  panel shows the default of a slot nobody has touched by reading it back
  off `<html>` — the alternative being a table here that is a copy of
  `:root` — so the DOM has to agree with the state before the next render
  looks. A `useEffect` runs a frame late, and a *child's* layout effect
  runs before its parent's, so neither can be the thing that writes it.
  This is the same bargain `applyTheme` has always made from inside
  `setTheme`.
- **A hex field must ignore its own echo, and only its own — and the echo
  has to come back in the form it was sent.** `#cc0` on the way to
  `#cc0077` is a valid three-digit hex, so it commits, comes back as the
  new value, and lands in the field the caret is still in: what appears is
  `#cccc00077`. Guarding on focus instead looks equivalent and is not — a
  `×` on that same row is an outside change arriving while the field still
  holds the caret, and it left the row advertising a colour the palette no
  longer had. So the row remembers what it last wrote and skips exactly
  that — which only works while nothing in between rewrites the value.
  It did: the read-back expanded `#cc0` to `#cccc00` for the sake of
  `<input type="color">`, which takes six digits and shows black for
  three, so the row could not recognise its own write and pasted the
  expansion over the caret. **The same normalisation in two places is the
  bug, not the mismatch**; the expansion now happens at the one control
  that needs it and the palette is read back verbatim. Caught in review
  after being shipped for it — see the typing note under *Verifying UI
  changes by hand* for why the browser check missed it.

And one that is about overlays in general: **a focus trap has to exclude
`:disabled`.** The last control on the panel is a row's `×`, which is
disabled whenever that colour is the stylesheet's own — the usual case —
so a trap that counted it was watching for a boundary the caret can never
reach, and `Tab` walked out onto the HUD. That is the `RowMenu` failure
(`AGENTS.md` already has it under `runKey`) reached by a different route:
`App` stands its own handler down for the panel, so a keyboard that
escapes it is a keyboard with nothing listening for `esc`. The panel needs
no `onBlur` close, though, and must not have one — it covers the screen,
so every outside press lands on its backdrop, and the native colour picker
is a window of its own whose opening would otherwise close the panel
underneath it.

### The MCP server is a client, not a second writer

`yaiba mcp` (`mcp.rs`) serves the plan to an agent over stdio. It reaches
yaiba through the **HTTP API**, never the database — opening `yaiba.db`
here would make it a second writer, against the one-process rule in the
projects section above, and would mean re-implementing every refusal the
server already makes. As a client it gets them for free: a cycle is a 409
carrying the server's own message, a summary's dates are still refused,
and an agent cannot reach a state a person could not type. The cost is
that yaiba has to be running, which `serve` checks up front rather than
letting the first tool call be the thing that fails.

Four things that were wrong first and are worth keeping right:

- **stdout is the protocol.** `main` initialises tracing on stdout for
  every other subcommand; the `Mcp` branch sends it to stderr instead.
  Without that the first log line is a parse error at the client, and the
  symptom — a server that connects and then dies on its first message —
  points nowhere near the logging call that caused it.
- **`Implementation::from_build_env()` reads the SDK's own
  `CARGO_PKG_*`.** It is the documented way to fill in the server
  identity, and on its own it made the client show the user
  "rmcp 3.1.0". Name and version are overwritten with `env!`, which
  expands in *this* crate. `Implementation` is `#[non_exhaustive]`, so
  that has to be a mutation rather than `..` update syntax.
- **A write reports the state it lands in, not a delta.** "The finish
  moved a week earlier" is the better sentence and was the first version,
  which read the state either side of the write. Three separate requests
  means anything editing in between is attributed to this edit — driving
  four writes at once, all four claimed the same change. A number that is
  only true when nothing else is happening is worse than no number.
- **The short id is the *last* UUID segment.** Ids are UUIDv7 and lead
  with a timestamp, so three rows created in one loop all rendered as the
  same eight characters — not a name. `resolve` matches the trailing
  segment as well as a leading prefix.

`#[tool_handler(router = self.tool_router)]` rather than a bare
`#[tool_handler]`: the bare form works, but the field then reads as dead
code and `clippy -D warnings` fails the build.

### The calendar has two halves, and only one of them can be a `:` command

`POST /api/gcal/push` is the whole feature; `yaiba gcal push` and
`:gcal push` are two clients of it, and neither reimplements anything —
the same arrangement `mcp` is in, one section up.

- **`login` cannot follow it, and the refusal is the feature.** The
  consent screen wants a browser and a listener on the machine somebody
  is sitting at, and the credential it returns is the *person's* rather
  than the project's (`credentials.toml`, no database touched), so there
  is nothing to POST and no route to POST it to. `:gcal login` therefore
  answers with the terminal command to run instead of falling through to
  "not a command", which would read as the whole feature being missing —
  which is exactly how it read before `:gcal push` existed.
- **`push` is spelled out, and a bare `:gcal` is a usage error.** This is
  the one command whose effect lands somewhere yaiba does not own — a
  calendar other people may be looking at, and one whose events it
  removes as well as adds. `:proj` can afford to open a picker on a bare
  word because a picker asks; there is nothing to ask here, so a bare
  verb that reached the route would be a write on an early ⏎.
  `check-gcal.ts` holds both of those, and holds completion to offering
  only the verb that works.
- **`Outcome::quiet()` is duplicated in `pushGcal`, deliberately and
  visibly.** The predicate is four fields wide and serialising a computed
  bool would put a second answer on the wire; what matters is that both
  copies count `refused` — an outcome of all zeros *and* three refusals
  is not quiet, and saying "the calendar already says what the plan says"
  above a list of failures is how the CLI got this wrong first.
- **The status line is one ellipsised line, so the counts go first and
  the refusals after.** A run that half landed looks exactly like one
  that landed, so the message drops from `ok` to `info` whenever anything
  was refused — the same bargain `pasteCells` makes.
- **A push is a write, so it goes through `liveOnly` — and the reason is
  not the usual one.** Nothing stale reaches the store: the server reads a
  live snapshot and schedules it against today, so a push from an
  `:asof` view would write a *correct* calendar. What would be wrong is
  the belief. Scrub to last Friday, press push, and events nobody else
  knows are provisional land on a calendar a team is reading. It shipped
  for review without the guard, on the reading that `liveOnly` is about
  stale values; the invariant is the one `liveOnly`'s own comment states —
  *every* write path calls it.
- **A second push is refused while one is in flight.** Event ids are
  derived from task ids, so the loser's inserts collide rather than
  duplicating anything — which is the problem: it would report a list of
  failures for work the first run was doing correctly. Nothing on screen
  changes during a push, so pressing it twice is the obvious thing to do.

### Where the blade is drawn, and how it is put away

Completion was the only effect for a long time: `x` swept a stroke across
the row and left the line-through behind. There are five now, and they
are one object seen at different moments rather than five decorations —
`flash.ts` holds the kinds and the timings, `check-flash.ts` holds the
stylesheet to them.

- **Three of them are a task's life**: `born` on create (the draw, left
  to right), `cut` on complete (the signature, unchanged), `slain` on
  delete (the cut with the magenta taken out, and the row falls away from
  it). The other two are `sever` on an edge and `wipe` across the shell.
- **An undo draws the stroke its ops describe, not one of its own.**
  `u` was the last gesture that changed the plan and left no mark on it.
  `runStep` reads the ops it is about to run — `restore` is a task born
  again, `delete` is one cut down, `patch` is a row redrawn — so a `u`
  over a forty-row paste draws forty, and the label is never consulted.
  `reorder` and the dep ops stay silent on purpose: flashing a reorder
  means flashing every row, which says nothing about which one moved,
  and an edge has a `sever` for being cut and nothing for coming back.
  The removals go first and wait `SLAIN_MS`, the same bargain
  `deleteSelection` makes — a row already gone has nothing to draw on.
- **Only `cut` spends magenta.** It predates the rule in the palette
  section above and is the one exception to it; the strokes added beside
  it are cyan, and a sixth should be too. A stroke is a moment, not a
  status, so it has no claim on a colour that means something.
- **A destructive stroke runs *before* the write, not after it.** An
  element that unmounts on the click has nothing left to animate, which
  is exactly why cutting a dependency — the gesture the app already
  *called* cutting — had no blade in it. So `deleteSelection` and
  `onUnlinkDep` both file their ops on a timer, and those two delays
  (`SLAIN_MS`, `SEVER_MS`) are the only place in the app where an effect
  costs a write any latency at all. Keep them short and keep them the
  shortest of the strokes. Everything else about the gesture still
  happens immediately — the cursor moves, visual stands down, the
  register fills — so a second `dd` inside the window names the row below
  exactly as it would have. What the window does leave open is a `u`
  typed inside it taking back the step *before* the delete, since the
  delete is not filed yet.
- **Both panes draw, because either can be the only one on screen.** In
  the gantt-only view the list is unmounted entirely, so a completion
  drawn on a row alone was a completion nothing drew. `flashes` goes to
  `TaskList` and `Gantt` both, and the bar clips its overflow so the
  sweep runs inside the task's own width.
- **A severed edge stops being clickable while it plays.** `Gantt` drops
  the `.gantt__link-hit` path, which is both true — there is nothing left
  to cut — and necessary: the hover rule it drives is written
  `.gantt__link-hit:hover ~ .gantt__link`, three classes' worth of
  specificity, and it would otherwise paint its grey dashes straight over
  the stroke with the pointer sitting right on it.
- **The wipe is an element, not `.app::before`.** That one is the boot
  and has already run; an animation only replays from a fresh node, which
  is what the `key={wipe}` counter is for. It is keyed on the *previous*
  view rather than a "have I mounted" flag so StrictMode's second pass
  cannot spend the flag and play a wipe over the boot sweep.
- **Every stroke has to be turned off twice, and `check-flash.ts` fails
  the build if one is not.** Office mode has to survive a shared screen
  and `prefers-reduced-motion` is not a preference to honour when it is
  convenient. Neither is visible to `tsc`, and the class names are built
  from the kind (`row--${kind}`), so a kind added with no CSS behind it
  compiles perfectly and draws nothing. Note the one asymmetry the check
  encodes: under reduced motion `row--slain` keeps its `opacity`, because
  blanking the row and *then* deleting it 200ms later is two disappearing
  acts for one delete.

### Super mode is a third theme, not a second switch

`data-theme` holds `dark`, `light` or `super`, and the loud mode is a
*value* of it. The alternative — a `data-super` toggle beside the theme —
is the one to argue back at, because it looks tidier and is worse: it
admits a fourth combination, office mode with the effects lit, which has
no meaning and nothing sensible to draw, and it makes every rule in the
section carry two attributes to say so. One attribute means the
combination cannot be expressed.

- **`gt` leaves super, and that is the rule rather than an accident.**
  It was `prev === "dark" ? "light" : "dark"` and had to become
  `prev === "light" ? "dark" : "light"`: the old spelling read super as
  "not dark" and sent `gt` further *into* the neon end, from the loudest
  screen in the app, at the moment somebody was reaching for the
  quietest. `gs` / `:super` is the other switch and lands on plain neon,
  deliberately not on "whatever you were in before" — a key that
  remembered would mean two things.
- **Every ambient effect rests at `opacity: 0` and draws itself out of
  its keyframes.** `prefers-reduced-motion` turns the whole section off
  with a single blanket `animation: none !important` rather than a list
  of selectors — a list is the second list to keep in step, which is the
  drift `check-flash.ts` exists to catch — and a blanket can only work
  when stopping the clock leaves nothing behind. `check-flash.ts` asserts
  both halves: the blanket is there, and every super rule that conjures
  an element with `content: ""` also states `opacity: 0`.
- **The palette rule survives being turned up.** Magenta is still the
  critical path and nothing else: the completion stroke keeps its old
  exception, the critical bars are what march and pulse in it, and
  everything invented for this mode — aurora, sheens, roll, bursts — is
  cyan and white. A decorative magenta would cost the most exactly here,
  where there is the most light to compete with.
- **The two screen-level effects are the one place the mode reaches the
  render tree.** The burst is not left to the stylesheet the way `--glow`
  is, because `.app` is a grid and an unstyled fourth child would take a
  row of it. The shake is spelled twice — `QUAKE_CLASSES` — because an
  animation replays from a fresh node or a different `animation-name`,
  and remounting `.app` would take the focus, the scroll positions and
  any open editor with it. Consecutive deletes alternate the two names;
  `check-flash.ts` asserts they name different keyframes *and* that the
  two keyframes are identical.
- **The caret's strikes are imperative, and that is the point.**
  `Strikes.tsx` makes its own nodes and takes them out on
  `animationend`. Routing them through state would put an `App` render —
  the component holding the task list, the schedule and the gantt —
  behind every keystroke, to add three elements that describe nothing
  and are gone in 400ms. Nothing there is state. For the same reason it
  hangs off one `window` listener rather than the inputs' own handlers:
  typing happens in a row title, the `:` line, search, the project
  palette and the owner panel, and a decoration is not a reason for five
  components to learn about each other.
- **The caret is measured, not counted.** `column × character width`
  looks right in a monospace app and is wrong the moment a title is in
  Japanese — those glyphs are full-width in every font `--mono` names.
  `measureText` on the actual prefix costs one call and is right in both
  scripts.
- **An IME sends `key: "Process"`, so the key path never sees Japanese
  at all.** Not just the keydowns flagged `isComposing` — every one of
  them, from the first, because with the IME on the keystroke goes to
  the IME rather than to the field. A printable-character test drops the
  lot. This shipped for review listening only for `compositionend`, and
  the effect it produced was a whole word typed in silence and one puff
  at 変換 — read from the outside as "Japanese isn't supported", which
  is how it came back. `compositionupdate` is the keystroke and is what
  had to be listened for; `compositionend` stays as the heavier commit.
  Confirmed rather than assumed: a `key: "Process"` keydown dispatched
  at the field draws nothing, before and after.
- **`animationend` is the only thing that removes a strike, and a hidden
  tab never sends one.** The document timeline stops advancing entirely
  when the tab is not visible — `document.timeline.currentTime` sits at
  0 — so nothing ends and nothing is removed. A person cannot type into
  a tab they cannot see, so the case that matters is the harness's:
  driving the app over CDP piles nodes up until `STRIKE_LIMIT` stops
  them, and the same freeze makes any check that waits for an effect to
  finish read as a broken effect. Confirm `document.visibilityState`
  before believing one. The cap is what keeps that bounded, and is worth
  keeping for that reason alone.
- **A stripe that marches is drawn straight, not diagonally.** The
  animation shifts `background-position-x`, and on a diagonal the loop is
  seamless only when the offset equals the stripe period over the cosine
  of its angle — an irrational number that will not survive anybody
  editing the stripes. Straight stripes make the offset the period.

### Gantt interaction traps

- **`.gantt__bar` has `overflow: hidden`** to clip the progress fill to
  its rounded corners. An absolutely positioned child that sits outside
  the bar's box is therefore clipped away entirely — invisible *and*
  not hit-testable. This is why the drag grips are siblings of the bar
  inside `.gantt__row`, with `left` set inline from the bar's live
  geometry so they follow a drag preview.
- **`.gantt__links` is `pointer-events: none`** so dependency arrows
  never steal a click meant for a bar. The one clickable path opts back
  in with `pointer-events: stroke` over an 11px transparent stroke; a
  1px line is not something a user can be asked to hit.
- **Drag listeners live on `window`**, installed per-drag in an effect.
  Commit through `commitRef`, never the closed-over props: they are
  memoised on the polled snapshot, so a refresh mid-drag would
  otherwise commit against a stale schedule and file an undo entry
  restoring a value nobody holds.
- **Hit-test a release with `document.elementFromPoint`, not
  `e.target`.** Touch and pen implicitly capture the pointer on
  whatever received `pointerdown`, so `e.target` at release is the drag
  handle. `onMove` uses the same call, so the drop highlight and the
  commit can never disagree.
- **The two panes must be able to scroll equally far.** They stay in
  step by mirroring `scrollTop`, and a pane asked for a position past
  its own end simply stops there — so any difference in scrollable
  height becomes a stretch of scrolling where the list moves and the
  gantt does not, growing until it is capped at the difference. The list
  carried a `40vh` tail below the last row that the gantt did not, so
  the last 40vh of scrolling silently slid every bar out from under its
  title. Both spend `--pane-tail` now, and `syncScroll` clamps to what
  the target can reach for what CSS cannot equalise — the gantt's
  horizontal scrollbar, which eats into its visible height. Anything
  added below either pane's rows has to be added to both.
- **`scrollIntoView` cannot see the sticky head, so the panes have to
  tell it.** `TaskList` keeps the cursor on screen with
  `scrollIntoView({ block: "nearest" })`, which measures against the
  scrollport and knows nothing about an element pinned inside it — so a
  jump *upwards* to a row above the viewport parked it flush against the
  top edge, with the two rows the header covers left invisible. `G` then
  `gg` on a long list was the way to see it: `scrollTop` landed on the
  head's own height rather than 0, and tasks 1 and 2 were simply gone.
  `.pane` spends `scroll-padding-top: var(--pane-head)` for it, and the
  head heights are that same variable so the two cannot drift apart. It
  is on `.pane` rather than `.pane--list` because the gantt mirrors the
  list's `scrollTop`: a row parked under one head is parked under the
  other. Same rule as the tail above — anything that pins itself over
  either pane's rows has to be paid for in the scroll padding, or
  `scrollIntoView` will hide rows behind it.
- **Following the cursor is two axes, and the panes own one each.**
  `Gantt` has always chased it horizontally — a bar scheduled months out
  is otherwise something to go hunting for — and left the vertical to
  `TaskList`, which is right while the list is mounted, because the two
  panes mirror `scrollTop` and a second pane scrolling itself would be
  two answers to one question. In the gantt-only view there is no list
  to ask, so there was nobody: `G` moved the cursor to the last task and
  the pane stayed at the top, with the cursor rows below the fold. The
  vertical follow lives in `Gantt` now behind `if (!onlyPane) return`,
  which is the same shape as the flashes drawing in both panes — either
  pane can be the only one on screen, so whatever a row needs has to be
  reachable from both. It is a `scrollIntoView` rather than arithmetic
  on `ROW_H` so the head's height stays the stylesheet's to know, and it
  cannot disturb the horizontal axis: `.gantt__row` is `left: 0;
  right: 0` over the whole timeline, so it always overlaps the
  scrollport and `inline: "nearest"` has nothing left to do.

### The date columns, and the picker over them

- **A cell commits by running the command, not by patching the field.**
  `commitDate` hands `runCommand` the line the keyboard would have
  typed, so `:end` still measures a duration back from the date, an
  actual span is still refused if it runs backwards, and a summary is
  still refused. A second implementation behind the mouse is the one
  that goes stale the next time either changes. It passes
  `selection: [task]` — a click names one row even in visual mode.
- **The keyboard opens the picker in every view.** `cs` / `ce` / `ca` /
  `cA` anchor on whatever is actually mounted: the cell (`data-date-cell`)
  when `:dates` is on, `.row--cursor` when it is not, and the cursor's
  `.gantt__bar` in the gantt-only view, where the list is gone entirely
  — `tab` reaches that view and the key handler has no `view` gate, so
  a chain that stops at the list anchors the panel in the top-left
  corner. Neither a display mode nor a view is a precondition for an
  edit; both are choices about what to *look* at. Reading the box out
  of the DOM is the trade the gantt already makes for hit-testing: the
  geometry is the browser's, and mirroring it into state would only
  give us a second copy to keep in step.
- **A popover opened on `mousedown` must `preventDefault`.** The panel
  focuses itself as it mounts; the browser's own focus move lands
  *after* that and puts it back on the cell, so the calendar opens
  unable to hear a key. The symptom is a panel that renders perfectly
  and ignores every keystroke — `document.activeElement` is what tells
  you, not the screenshot.
- **`picking` must not outlive its row.** The key handler stands down
  while a picker is up, exactly as it does for the project palette, so a
  `picking` left pointing at a deleted or filtered-out task swallows
  every keystroke with nothing on screen to escape from. An effect drops
  it whenever the row leaves `visible`.
- **The picker is keyed on its cell.** Clicking straight from an open
  picker onto another cell never renders a null `picking`: a real mouse
  dispatches `pointerdown` and `mousedown` in one task, so the
  outside-click close and the new open batch into a single render.
  Unkeyed, React reuses the instance and its `cursor` — seeded once at
  mount — keeps showing the month you paged to for the *previous* cell.
- **Style the columns by class, not by sibling.** Painting the actuals
  with `.row__date--opens-actuals ~ .row__date` out-specifies the single
  classes that carry state — empty, locked, picking — so the state
  silently loses on exactly those two columns. Every rule from the base
  down is one class, and later wins.
- **`h` / `l` are one motion, resolved at two scales.** They fold (#82)
  *and* walk the cells (#87), and the two are not a conditional on the
  display mode — which would be the "a display mode is a precondition
  for an edit" this file refuses six bullets up. They mean one step out
  and one step in; a cell is a smaller step than a subtree, so the cells
  answer first and the fold answers at the leftmost one, where there is
  no cell further out. `compact` has a single column, so every `h` / `l`
  there reaches `foldStep` with nothing in front of it — identical to
  what #82 shipped, and asserted as such in `check-cells.ts` rather than
  promised in a comment.
- **Neither half of that decision lives in the key handler.**
  `cellStep` says which of the two owns the key, `foldStep` says what
  the fold does; both are pure and both are run by `web-build`. A rule
  only a real keyboard can check is how #80 shipped.
- **An edit key edits the cell under the cursor — every edit key, not
  just `⏎`.** `i` / `I` / `a` / `A` / `cc` shipped reading the row and
  `⏎` reading the cell, so walking to `end` and pressing `a` opened the
  *title*: the walk was somewhere to look rather than somewhere to
  work, which is the display-mode-as-precondition trap from the other
  side. `cellEdit` is the one rule now, and `⏎` runs it too. On the
  title they still differ by caret and by whether the old text is kept,
  which is the only question a panel has no answer to. **`cc` is the
  exception that isn't:** it is *spelled* after the `c` family, where
  `cs` / `ce` / `co` each name a field and reach it from anywhere, but
  the spelling is not the rule it lives under — what the fingers mean
  by `cc` on a cell is that cell, and jumping back to column one from a
  date you had walked to is the same surprise the insert keys were
  fixed for. Nothing is lost: both panels carry a `clear`, and the
  title is one `h` back, or `:title`.
- **A put runs the command line, a yank reads the field.** `cellWriteLine`
  returns the line the keyboard would have typed and `pasteCells` runs
  it, so `:end` still measures a duration, an actual span that runs
  backwards is still refused and a summary's plan is still refused —
  none of it restated at the paste. `:title` exists for exactly this
  reason: the title was the one field with no command behind it, and a
  block carrying a title column had no line to run.
- **`end` is written in a second pass.** It measures back from the row's
  start, so a block carrying both would compute the span against the
  start it is in the middle of replacing. Two awaited passes, then the
  filed undo steps are merged — one gesture is one `u`, the same shape
  `paste` uses for rows.
- **Two registers, and `p` puts the last one filled.** Rows create
  tasks, cells overwrite fields on tasks that exist; a `p` that guessed
  from the cursor would guess wrong on the row you were about to
  duplicate. `lastYank` is the whole rule. `P` stays row-only — a cell
  block overwrites where you point it, so it has no side to land on.
- **Nothing is dropped silently.** A block that half landed looks
  exactly like one that landed, and the columns it missed are the ones
  nobody thinks to check, so `pasteCells` names every reason it skipped
  something and downgrades the message from `ok` to `info`.
- **The cell cursor is derived, not reset.** `cellRaw` holds where you
  walked to and is clamped through `cellColumns(columns)` on every
  render, so turning `gd` off cannot leave the handler holding a column
  nothing is rendering — the same hazard as `picking` outliving its row,
  without needing an effect to catch it. It is deliberately *not*
  cleared when the cursor row changes: keeping the column while `j`
  moves is what makes a column fillable straight down the page, which is
  the whole point of #87.
- **`V` is linewise, and that is what decides the verb — not the verb.**
  It shipped as "the same rectangle, pinned to the full width", so
  `V j j y` took six cells where `V j j Y` took two rows, and the two
  readings would have split again the moment `d` arrived. `V` selects
  *rows* now: `y` fills the row register there and `d` deletes the tasks,
  exactly as `Y` and `dd` do. `v` is the only cellwise one. A key that
  asks "which am I?" reads `visualLineRef`, and nothing branches on which
  letter was pressed.
- **Being a prefix is a property of the mode.** `y` and `d` wait for a
  second key in normal, where `yy` / `dd` mean the row, and fire on their
  own in visual, where you have already said what you are acting on.
  Nothing is lost to a doubled habit: the first key leaves visual, so the
  second lands in normal and simply waits there.
- **`x` is the picker's own key, lifted onto the grid.** `DatePicker`
  has always read `x` as clear, so `x` on a cell is that same reading one
  level out — `cellClear` is the whole rule, `dl` is vim's spelling of it,
  and `dh` deliberately does not exist because it would edit the cell
  *beside* the cursor. Two cells answer differently and both are asserted
  in `check-cells.ts` rather than promised here: `end` is refused through
  the same `clearable` flag that hides the picker's clear button, and the
  title is `cc`, because `finishEdit` refuses a blank title so "clear the
  title" has no committed state to land in. Done moved to `<space>`,
  which was already an undocumented alias for `x`.
- **Standing visual down means all four pieces.** `deleteSelection`
  cleared the mode and the row anchor but left `anchorCell` and
  `visualLine` set. That was inert while only `dd` reached it — nothing
  outside visual reads either — and became a linewise flag surviving into
  the next selection the moment `V` + `d` arrived. `leaveVisual` is the
  shape to copy, and note it stands *down* rather than standing by: it
  returns early unless the mode is still `visual`, so a path that opens an
  insert first (`x` on a title) has to call it *before* the edit or it
  does nothing at all.

### A closed fold is one row to an operator

`rows.ts` is the row register's `cells.ts`: the block `yy` / `Y` / `dd`
fill, and what a put rebuilds from it. `check-rows.ts` holds it to that.

- **The fold state decides the unit, and nothing else does.** `yy` /
  `dd` on a *closed* summary take the subtree under it; on an open one
  they take the row. Vim's `foldenable` rule, and the argument for
  keeping it rather than making containment the unit is that the fold
  state is exactly what separates the two cases. Open, the children are
  on screen: acting on them would be acting on rows the gesture did not
  point at, and a `dd` there leaves orphans *drawn at the root*, which
  is what deleting a heading does anywhere else and is one `u` away.
  Closed, they are not on screen: a summary alone copies to a task with
  no dates at all (its dates are the union of its children's, its
  progress their roll-up), and a summary alone deleted leaves children
  whose parent is gone while `collapsed` still holds the dead id — so
  `ancestorsOf` filters every one of them off the list. Present in the
  plan, reachable only by `zR`; from the outside that read as "deleting
  a folded phase eats the tasks".
- **Closed means `collapsed`.** A filter hides rows without claiming
  they are folded, so it never makes a summary a group — a block that
  grew because of a query typed earlier would be `yy` meaning two
  things. But once a fold *is* closed the subtree comes from the plan,
  so it is whole regardless of what else the view hides. A fold nested
  inside a closed fold adds nothing; a closed child under an open
  parent is not reached at all, because nothing selected it.
- **Which fields a copy carries is `paste`'s single patch, and it is
  deliberately not all of them.** `notes`, `assignee`, `priority`,
  `start`, `duration_days`, `due` and `tags` land on every row of the
  block; `status`, `progress` and the two actuals do not, because a
  duplicate is work that has not happened. A copy of a finished phase
  that arrived already done would be a plan nobody could work from.
- **The cursor lands on the first row the delete did *not* take.**
  Counting `selection.length` rows down the screen overshoots, since a
  folded subtree is in the block and not in `visible`.
- **Edges inside the block travel with it; edges leaving it do not.**
  The rule the nesting already followed, asked of two endpoints instead
  of one. `copiedDeps` re-points both ends at the copies and carries
  `lag_days` with them, because an edge that quietly became the default
  spacing would move the copy's dates — the one thing a duplicate must
  not do.
- **The edges are drawn after the loop, and through `run`.** A `to` is
  routinely a row further down the block, which does not exist while its
  `from` is being created. Filed as one more step and then merged into
  the paste's, so one `u` takes back the rows and the edges together.
- **The block is a snapshot.** Every field a put writes comes from the
  register rather than the live task, so the edges do too: a dep drawn
  after the yank is no more in the copy than a title typed after it.
- **What is still open:** a `collapsed` holding an id no task has is
  only reachable by a peer's delete now, not by yours. The fix belongs
  wherever `collapsed` is reconciled with the tasks that exist, not
  here.

### A project is a database file

`projects.rs` is an *index*, not a scope. Nothing in `yaiba-core` or
`yaiba-sync` knows what a project is: `entries_since` hands a peer the
whole CRDT log, and `SyncNode::join` overwrites `sync_room_key` for the
replica. Two projects stay apart only by living in different databases —
adding a `project` column would not change that, because the sync
protocol would still ship every row of it.

- **One process holds every project, each with its own `SyncNode`.**
  Identity lives in the database (`sync_secret_key`), so N projects means
  N endpoints — which is exactly what N processes did before, so no
  ticket changed and no migration was needed. The tempting alternative
  (one endpoint per machine, rooms telling projects apart) saves a socket
  and costs every non-default ticket, because the endpoint id is derived
  from the secret being discarded. Don't reach for it without a reason
  worth that.
- **`AppState` serves the active project through `store()`, never a
  field.** The projects vector is fixed at construction so an index into
  it stays valid, and the index is atomic so a switch is visible to every
  cloned `AppState` — axum hands each request its own clone, and a switch
  that only applied to the request that made it would be no switch at all.
  Index 0 is the project that was asked for.
- **Only the active project's failures are fatal.** A background project
  that won't open, or whose endpoint won't bind, is warned about and
  skipped. Otherwise one stale registry entry could lock you out of yaiba
  entirely.
- **The default database is adopted on sight, not on open.** Registration
  used to happen only when the server started, so everyone already using
  yaiba saw `yaiba list` report nothing and `yaiba open` raise an empty
  picker — with their tasks in `yaiba.db` the whole time. `load_registry`
  seeds it on every entry point. `seed_default`'s inner `seed` takes the
  path so tests never touch `YAIBA_DATA_DIR`: `std::env::set_var` is
  `unsafe` in edition 2024, and the environment is shared across parallel
  tests.
- **Register before touching the network.** `main` files the project in
  the registry *before* `SyncNode::start`. The first sync against an
  offline peer blocked past that point and left an unnamed database on
  disk with nothing in `projects.toml` pointing at it.
- **The initial pull is bounded** (`FIRST_SYNC`). `SyncNode::run` retries
  every 30s anyway, so a slow handshake costs a delay; awaiting it
  unbounded cost the UI, because the listener is bound after it.
- **Top-level flags are `global = true`.** Subcommands start the server
  now, so `yaiba open work --port 9000` has to parse. Without `global`
  clap rejects any flag written *after* a subcommand, and every flag
  silently becomes prefix-only.
- **A free name is not a free file.** `joined_db_path` runs the name
  through `slug()`, so `work` and `work!` are one database — and opening
  an existing one as if it were new either fuses two projects or, for
  `join`, overwrites the room key and cuts its peer off. `new` and `join`
  both go through `db_for_new_project`, which checks `find_by_db` and file
  existence, never just `find`. Any future "start a project" path has to
  go through it as well.
- **`same_path` folds `/` to `\` on Windows.** Both separate there, so a
  byte comparison called `C:/x/a.db` and `C:\x\a.db` two databases. That
  is reachable from one `YAIBA_DATA_DIR` typed two ways, and it silently
  defeated the collision check above until a manual run caught it — the
  unit tests all built their paths the same way, so they agreed with each
  other and with the bug.
- **`join` and `merge` are opposites, and one word used to mean both.**
  `join` opens the peer's tasks as a project of their own; `merge` puts
  both task sets in both replicas and leaves this one's sync room, which
  has no undo. Until v0.21 the second of those was spelled `--join` — a
  flag, beside a `join` subcommand doing the opposite, plus a `:join` in
  the UI that was the *flag's* reading. That cost a real separation, and
  the person it cost had read the docs. The lesson to keep: a
  destructive operation must not share a name with its safe counterpart,
  and if it must differ, it should be the destructive one that is longer
  to type. Every path in and out of `join`/`merge` is now one word for
  one meaning, and `--join` refuses with both replacements named — never
  mapped onto either, because it *did* the merge (so routing it to
  `merge` preserves the accident) and people reached for it wanting
  `join` (so routing it there changes what a working command does).
- **`leave` is the way back out, and it has to be both halves.**
  `SyncNode::leave` forgets the peers *and* mints a room. Dropping the
  peers alone stops this replica dialling out and nothing else — the
  others still hold this endpoint's id and the room, and `serve` files a
  peer that presents the room the moment it arrives, so the next inbound
  sync would put the whole group back. The test does not check that we
  stopped dialling; it makes the peer dial *us*, which is the direction a
  half-done leave quietly restores.
- **Giving up the room and admitting a peer are one critical section.**
  `serve` runs on its own spawned task, so a `leave` that swapped the
  in-memory room *after* its store write left a window where an inbound
  peer passed `room_matches` against the old room and filed itself after
  the clear — on disk as well as in memory, so a restart loaded it back.
  Both take the store lock around the whole decision now. That fixes the
  ordering to store → room/peers everywhere, which is why `sync_with`
  binds the room to its own `let` before building `Hello`: inline in the
  struct, the temporary guard lived to the end of the statement and held
  room across `with_store`, the one inversion that could deadlock.
  The two disk writes are one transaction for the same reason a grain
  coarser — a crash between them is the half-done leave on disk.
- **Leaving moves the ticket, and that is the surprise worth saying out
  loud.** A ticket is the endpoint and the room together, so a new room
  cuts off every replica holding the old one — the user's own second
  laptop included. The secret key is deliberately kept, so the replica
  stays itself and its history is untouched. What no version of this can
  do is take anything back: whatever synced is on their disk for good,
  and a message implying otherwise would be a lie about a CRDT.
- **It runs through the server rather than as a side-door write.**
  Clearing the peers and minting a room needs no endpoint at all, so a
  standalone `yaiba leave` writing straight to the database is the
  tempting shape — and it is a second writer against a running yaiba,
  which holds the room and the peer set in memory as well as on disk, so
  the next thing to touch either would undo it. Same one-writer rule
  `mcp` follows, for the same reason; `Target::leave` carries it through
  startup.
- **`:join` in the UI is the safe one now, and that became possible
  rather than being an oversight.** It was the flag's behaviour because
  one server held one database. `AppState` holds every project with its
  own `SyncNode`, so `POST /api/projects/join` can create a database,
  register it, bind an endpoint and adopt the ticket without a restart —
  it is `create_project` plus a ticket, which is why both routes go
  through one `open_new_project`. When a doc comment explains a UI
  limitation by a constraint, check the constraint still holds.
- **A `bool` flag's clap `env` is parsed, not sensed.** `#[arg(long,
  env = "…")]` on a `bool` runs the environment value through clap's
  bool parser, so `=1`, `=0` and `=` (empty) all make yaiba *exit* with
  "invalid value" instead of starting — and `1` is what everyone types.
  `Cli::relay_only()` reads a *non-empty* value with `var_os`, the same
  way `updater::disabled_by_env` does for `YAIBA_NO_AUTOUPDATE` — bare
  `.is_some()` would make `YAIBA_RELAY_ONLY=` mean *on*, against both
  that precedent and what clearing a variable means anywhere else. Only
  `YAIBA_UPDATE` can afford clap's `env`: its values are the enum's.

### Neither side of the exchange may slam the door

`sync_with` and `serve` are one round trip — hello, offer, push — and
both sides used to hang up the moment they had written their last frame.
That cost the push, every time, in the direction nobody watches.

- **`finish()` is not "sent", and closing is not free.** `finish()` says
  only that this side will write no more. `conn.close()` puts a
  CONNECTION_CLOSE on the wire immediately, and a peer still reassembling
  a stream is entitled to drop it when that frame lands — so the frame
  written one line earlier never arrives. **Dropping a `Connection` does
  the same thing**: it closes with code 0, which is how `serve` was doing
  it without a `close()` call anywhere in it. Both ends had this and each
  hid the other while the tests were single-sided.
- **What it looked like from the outside** is the reason it survived a
  release: the dialler received the offer, so the other replica's edits
  kept turning up within the 30s tick and sync read as working. Only the
  push was lost, so the dialler's *own* edits went nowhere — and the 30s
  retry re-ran the identical exchange rather than repairing anything. The
  HUD agreed with the wrong side, because `peer_ids()` on a joiner is
  filled by `join()` from the ticket alone, with no contact of any kind.
  "1 peer" there means "I wrote their id down".
- **The waits are deliberately different.** The dialler reads its peer's
  stream to EOF, because `serve` finishes only after merging the push:
  the EOF is proof the push was *acted on*, which `stopped()` would not
  give — it says bytes were acknowledged. The listener uses `stopped()`,
  because all it needs is its own FIN out of the door. Neither is a wire
  change, so replicas either side of the upgrade still pair up.
- **A peer is filed before a single entry is handed over**, right after
  the room check, not at the end of the exchange. The room key is the
  whole authorisation and they have just presented it. Filing at the end
  meant any failure in the tail left this replica having given away its
  entire dataset to a peer it kept no record of — and with no record it
  never dials back, so one dropped frame became a permanently one-way
  pairing instead of something the next tick fixed. `serve` must never
  register *before* `room_matches`, which is what
  `a_stranger_is_refused_and_filed_nowhere` is there to hold.
- **The tests bind loopback only** — `presets::Minimal`,
  `clear_ip_transports()`, then an explicit `127.0.0.1:0`, with a shared
  `MemoryLookup` standing in for discovery. That keeps them off CI's
  network and away from the firewall prompt in the section below, which
  on the machine this bug was found on cannot be answered at all.
  `SyncNode::serve_on` exists for that and for nothing else.
- **Assert both directions from one exchange.** One direction working is
  exactly what this bug looked like. The tests need no sleep: after the
  fix, `sync_with` returning *is* the proof the far side merged.
- **Every wait on a peer needs a ceiling, and the QUIC idle timeout is
  not one.** A peer whose endpoint driver still answers while its
  application is wedged — blocked on a slow store write inside `merge` —
  keeps the connection healthy while never writing the frame this side
  waits for, so the transport sees nothing wrong. `sync_all` walks its
  peers *in sequence* and `POST /api/peers` awaits it directly, which
  makes one unbounded wait the whole replica's problem plus an HTTP
  request that never answers. `EXCHANGE` bounds one exchange; only the
  startup pull was bounded before, by `FIRST_SYNC` in the binary. Cheap
  to abandon: the driver retries every `IDLE_SYNC` and a CRDT exchange
  is idempotent, so a ceiling costs a delay and never data.

### The firewall prompt on startup is the sync endpoint's

The HTTP listener defaults to loopback, which no desktop firewall asks
about. What raises the Windows dialog on every start — the one wanting
an administrator, which a locked-down machine's user cannot supply, so
it returns forever — is `SyncNode::start`, via iroh.

- **Two separate causes, and stopping one is not enough.** iroh binds
  UDP on `0.0.0.0` *and* `[::]`, and its portmapper probes the gateway
  with SSDP multicast. `Transport::RelayOnly` therefore pairs
  `clear_ip_transports()` with `PortmapperConfig::Disabled`.
- **Verify it by looking at the sockets, not the dialog.** A machine
  that has already been answered once never shows the prompt again, so
  the prompt is not the test — `Get-NetUDPEndpoint -OwningProcess <pid>`
  is. Direct binds two UDP sockets, relay-only binds none, and what is
  left in both is the UI's loopback TCP listener, which is not what the
  firewall was ever asking about.
- **Relay-only still syncs, and the ticket is unchanged.** A peer dials
  a public key; which transport answers is not part of the ticket, so
  relay-only and direct replicas pair up in either direction.

### yaiba never asks a shell to run anything

`browser.rs` is the only place yaiba hands work to the operating system,
and on Windows it calls `ShellExecuteExW` rather than spawning
`cmd /C start`. The module header carries the full argument; the part
that belongs here is the rule and the bill.

**A URL — or any other value — must never reach a command interpreter.**
`start` is a `cmd` builtin that calls `ShellExecute`, so the detour
bought nothing and cost twice:

- **`cmd` parses what it is given.** It splits on `&`, and an OAuth URL
  is mostly `&`. The launcher was correct for as long as the only URL it
  saw was `http://localhost:8188`; `gcal login` handed it a consent URL
  and everything after `client_id` ran as commands of its own. v0.23.1
  patched that by quoting, which then had to *refuse* any URL containing
  a quote. `ShellExecuteExW` takes the string as one opaque argument, so
  there is nothing to quote, escape or turn away.
- **CrowdStrike quarantined a v0.23.0 binary for it.** An unsigned
  executable in a user-writable directory (`~/.cargo/bin`) spawning
  `cmd.exe` with a long external URL is T1218 proxy execution, and while
  the URL was unquoted `cmd` was visibly trying to execute
  `response_type=code` and a base64 PKCE challenge as commands — which
  is a command injection to anything watching. The OAuth parameters also
  went into process-creation telemetry, which is not where a `client_id`
  and a PKCE challenge belong.

**Verify it on the process tree, not the browser window.** A browser
opening proves nothing about how: `Get-CimInstance Win32_Process -Filter
"ParentProcessId=<pid>"` must come back empty. That the *right* URL
arrived is a separate question and needs a listener of your own —
the startup URL has no `&` in it, so it is the one case that never
broke, and testing with it proves nothing. Point the launcher at a
local echo server with a full OAuth query and read back what the
browser actually requested.

### Whose CA roots iroh trusts, and why not `platform-verifier`

`ca_tls_config` in `yaiba-sync` hands iroh the machine's own CA roots
on top of the embedded Mozilla list, so a TLS-inspecting proxy's
interception CA is trusted for relays, pkarr and DNS-over-HTTPS. Without
it those connections fail `UnknownIssuer` and relay-only sync — what a
locked-down machine is told to use — does not work at all.

- **`CaTlsConfig::system()` is the trap, not the fix.** iroh ships a
  `platform-verifier` feature and it is the obvious answer; on Windows
  it breaks *every* relay. The default relay hostnames are absolute —
  `aps1-1.relay.n0.iroh.link.`, trailing dot — and
  `rustls-platform-verifier` passes that name to CryptoAPI verbatim,
  which compares it against the certificate's dot-less SAN and returns
  `CERT_E_INVALID_NAME`. The symptom is `NotValidForName` on a
  certificate that is perfectly valid; webpki folds the root label away
  and never sees a problem. Roots from the OS, name matching from
  webpki, is the combination that works.
- **The embedded roots stay underneath.** A host with no CA bundle at
  all — a bare container — would otherwise have nothing to verify with,
  and that is `bind()` failing, which for the active project is the
  server refusing to start.
- **`SSL_CERT_FILE` / `SSL_CERT_DIR` now work**, because
  `rustls-native-certs` honours them. `webpki-roots` reads neither,
  which is why no environment variable could rescue a shipped binary
  before this.

### The project palette

- **Switching clears everything derived from the old project.** Cursor,
  visual anchor, `:only` focus, folds and the filter all name things that
  do not exist in the project being switched to — a filter carried across
  would silently hide the new project's tasks and read as the switch
  having lost them.
- **The palette owns the keyboard while it is up.** `onKey` returns early
  on `showProjects`, the same way it does for insert / command / search,
  and the palette's own handler calls `preventDefault` *and*
  `stopPropagation` on every branch it handles. Without that the task
  cursor moves behind the overlay while you are picking.
- **The cursor is clamped against the filtered list, not stored into it.**
  Filtering to fewer rows than the cursor index would otherwise leave
  `<enter>` picking nothing, which reads as the palette ignoring you.
- **A rename is not a switch.** Same database, same tasks, so the view
  keeps its cursor, filter and folds — clearing them for an operation
  that changed nothing but a label is the same surprise from the other
  direction. Create and forget *do* clear, because both land you on a
  different project.
- **Only filtering filters.** Rename and confirm keep the whole list on
  screen so the row being acted on stays visible, which is why `matches`
  short-circuits on `mode.kind`.
- **Confirm shows no input, so something invisible has to hold focus.**
  Without `.palette__offscreen` the panel receives no keys at all and
  `<enter>` does nothing — a state that looks interactive and isn't.
- **Row actions render on the cursor row only.** On every row they are a
  wall of buttons, and `forget` becomes something a mis-click reaches.
- **A bare verb is decided by what exists, not by which verb it is.**
  `:proj new` / `rename` / `forget` with nothing after them switch when a
  project by that name is open — otherwise a project genuinely called
  `new` is unreachable from the command line — and are a usage error when
  none is, which is the likelier reading. `runCommand` takes the open
  names for exactly this. The first version special-cased `rename` into
  an unconditional usage error and left the other two falling through,
  which broke this rule for one of the three; deciding it by existence is
  what let reachability and a good message stop competing.

### Where UI state is remembered

Two scopes, matching what the project switch already treats as portable.
Settings that name no task — **view, zoom, columns, sort** — are global,
in localStorage under `yaiba:view` (`uiState.ts`), the same pattern as
`yaiba:theme` / `yaiba:lang`. State that names task ids — **folds, focus,
filter, fold level** — is per-project, in the project database's `meta`
table behind `GET`/`PUT /api/ui`, so a rename keeps it (same database) and
it never syncs to a peer (`meta` is not part of the CRDT log; `put_ui`
deliberately does not bump `notify`).

- **Saves are gated on `uiLoadedRef`, checked twice.** Writing the
  mount-time defaults before `GET /api/ui` answered would turn every
  reload into the reset this exists to fix, and a debounced write armed
  just before a switch would land the outgoing project's state in the
  incoming one's database — so the gate is closed *before* the server
  moves, and re-checked inside the timer callback too.
- **Every path that changes which database is served closes it, not just
  `switchTo`.** Create, forget and join all land you on a different
  project, and all three closed it on the way *back*, inside
  `adoptProjects` — by which time the server had already moved and a
  debounce firing mid-request had already written the outgoing project's
  folds into the incoming one. `landOnProject` is the one place that
  closes it now, and it exists because the rule was written down for
  `switchTo` specifically and the three siblings were read as exempt.
  Note the window is not a formality: `joinProject` pulls from the peer
  before it answers, so it can be seconds wide. On failure nothing moved,
  so the gate reopens — after `failProject`, not before it.
- **A restored focus is validated against the task list.** A peer may
  have deleted its root since the state was saved; showing the subtree of
  a task that no longer exists renders an empty list, which reads as the
  app having lost the plan. Folds need no such check — an id in
  `collapsed` that is gone is simply never matched.

### Invariants worth knowing before changing the graph

- **The reference date moves the line, not the plan.** `today` reaches
  exactly one thing inside `schedule()`: the drawn window's left edge.
  No task's dates depend on it, and that is what makes `:asof` a report
  rather than a re-plan — scrub to Friday and the bars stay where they
  are, so the ones the line has passed are visibly late. Anything new
  that wants to read `today` in the scheduler is almost certainly the
  bug this rule exists to prevent; ask whether it belongs in the *view*
  instead.
- **An unpinned task starts on the day it was typed** (`created_day()`,
  local — `created_at` is UTC and the trap is documented on both it and
  `Store::snapshot_at`). This anchor has now been wrong twice, and both
  wrong answers moved on their own: `project_start` (#85) sank every new
  task to the oldest pin in the plan, and `today` (#88) slid unstarted
  work forward a day every day, so an untouched plan finished later each
  morning and `:asof` silently re-planned. `created_at` is the only date
  a task carries that cannot move by itself. The cost is deliberate: an
  old unpinned task sits in the past rather than at today's edge, which
  is what being late looks like. #88's argument — "a plan for work that
  has not happened cannot honestly begin before today" — is the reading
  that hid the drift, and is not the one to restore.
- **The drawn window is asked of the schedule, not of the pins.**
  `project_start` is the minimum of the *computed* starts, capped at the
  reference date so the line stays in frame. It read the pins while an
  unpinned task could never start before `today`; anchored on the
  creation day one routinely does, and a bar left of the window is drawn
  at a negative offset inside a pane whose `scrollLeft` stops at 0 —
  stored, and on screen for nobody. `App.tsx` widens the same window for
  the actual rails, which have always been able to predate the plan.
- **Cycles are refused server-side.** `Store::add_dep` calls
  `graph::would_cycle` and returns 409; it catches indirect loops, not
  just the two-node case. Client-side previews are a convenience and
  must agree with it, never replace it — including the expansion below,
  which is the part a preview is most likely to get wrong.
- **A pinned start is a floor, and a pin adjusts the lag it crosses.**
  The forward pass takes `max(pin, pred_end + lag)`, so a pin dropped
  inside an edge's lag used to slide to the day the edge asked for —
  the date visibly ignored. `pinStartOps` (web `commands.ts`) is the
  one place that rule lives now: the pin adjusts every crossed edge's
  lag to the spacing the date implies, and a pin before a predecessor's
  finish — which would invert the edge — is refused. `:start` runs it,
  and the calendar picker, a cell paste, the bar drag and `.` / `,` all
  commit through those; the gantt's move preview clamps at the same
  floor (`earliestStart`) so what you see is what the release commits.
  A fifth path that patches `start` directly is the one that goes
  stale.
- **A summary is not scheduled, and every edge is expanded to leaves.**
  A task with children takes its span from their union and its progress
  from a duration-weighted roll-up; only leaves are ever scheduled.
  Giving a summary its own dates produces a second answer competing with
  the roll-up, so instead `graph::expand` rewrites each edge to run
  between leaves before either pass sees it: `A -> S` becomes `A -> leaf`
  for every leaf of `S`, `S -> B` becomes `leaf -> B` (the forward pass
  takes the `max`, so `B` waits for the whole bracket), and `S -> T` is
  the cross product. Both passes, the slack that follows and
  `would_cycle` all run on the expanded graph; the roll-up is the only
  thing that does not.
  - **Ask the expanded graph, not the written one,** for anything about
    dates or reachability. Before this existed, an edge touching a
    summary drew, survived the cycle check and moved nothing in either
    direction — `A -> S` named a task the forward pass skips, and
    `S -> B` looked up a finish the roll-up had not computed yet.
  - **Expansion makes some pairings cycles that were not.** An edge
    between a summary and anything inside it becomes "this leaf must
    finish before itself", so it is refused now — correctly, where it
    used to be accepted and then silently ignored.
  - **A leaf stands for itself.** `leaves_beneath` is bounded against a
    parent cycle, and a subtree resolving to no leaves falls back to the
    task itself so its edges stay in the graph rather than vanishing.
- **A malformed graph is a state to survive, not an error to refuse.**
  Two peers can concurrently close a dependency loop or re-parent into
  a cycle, so the renderer degrades rather than throwing.

### A duration is counted in something, and the calendar is what

`calendar.rs` holds the whole notion; `graph.rs` asks it for every date
step and contains **no `if mode` at all**. That is the design, not a
coincidence: `Calendar::default()` is `Days` mode, where `advance` is
`plus_days`, `snap_forward` is the identity and `count` is
`num_days()` — so one code path serves both, and the scheduler tests
that predate calendars still assert the old behaviour by passing the
default. If a branch on the mode ever appears in the scheduler, the
degradation has stopped working and that is the bug to fix.

- **It ships off, and that is load-bearing.** Turning it on moves every
  finish date later, so an upgrade must not do it. This is the same rule
  the `created_day` anchor is written under, one field along: nothing
  about a plan may move on its own.
- **The calendar is in the CRDT log, not in `meta`.** Every replica
  computes the schedule itself from tasks and deps, so a calendar that
  stayed local would mean two people reading different dates off the same
  plan. `meta` is where the things that must *not* travel live (identity,
  room key, folds) — a project setting that changes computed dates is the
  opposite of that.
- **One predicate, two consumers.** `is_working` is what shades the chart
  *and* what the scheduler walks, and it means something in `Days` mode
  too — the weekend stripes are it. A second predicate for shading is a
  second answer to keep in step; the client's `isOffDay` is a rendering of
  the resolved payload, not a reimplementation.
- **The bundled table is a value, never a boolean.** It came within one
  commit of shipping as `jp: bool`, which bakes "Japan or nothing" into
  the type; the review question was literally "え、日本専用?". The general
  mechanism is `DayMark` — mark any date, in bulk, through
  `PUT /api/calendar` — and `HolidaySet::Jp` is a convenience on top for
  the one country whose dates move by law. Another region is one variant
  plus one function, with nothing stored or on the wire changing.
- **The Japanese table is answered per date, not per year.** 振替休日 and
  国民の休日 are derived from a handful of neighbouring days, so there is
  no year cache to invalidate and nothing needing interior mutability
  behind the `&self` the scheduler holds. 振替休日 walks *backwards* —
  "is there a Sunday holiday behind me with only holidays in between" —
  which is what makes Golden Week come out right. Two dates the Imperial
  transition created (2019's 4/30 and 5/2) are deliberately **not**
  listed: once 即位の日 is in the table the sandwich rule produces them,
  and a listed date would be a second answer.
- **A pin stays a floor.** `snap_forward` on the pinned start is what
  makes a task pinned to a Sunday begin on the Monday *without* the
  stored pin moving. The plan is what the user typed; the schedule is
  what the calendar allows.
- **Slack is counted through the calendar as well.** Otherwise "slack 3d"
  means three squares, two of which nobody works. Only the *sign* decides
  the critical path, so this is about the number meaning what it says.
- **Everything saturates; nothing panics.** `duration_days` has never been
  bounded, and a peer can send a week mask with no working day in it. An
  empty mask degrades to "every day is worked" (otherwise no date could
  ever be scheduled and every walk would run to the cap), and the walks
  are capped at `MAX_WALK` and saturate — the same bargain `plus_days`
  makes. Note the deliberate asymmetry: the **API refuses** an empty week
  with a 400, while the **core accepts and degrades** it, because one is
  a person typing and the other is a replica merging.
- **`:asof` reads the calendar as it is now.** Same rule `snapshot_at`
  already states for titles, dates and the breakdown: LWW keeps no
  history for them, and inventing one is worse than the honest
  limitation.
- **The version skew is real and is documented rather than hidden.**
  Because the table lives in the binary, a replica that knows a region
  resolves later finishes than one that does not, until both upgrade.
  Storing the resolved dates instead would trade that for a calendar that
  goes stale the year after it was written, which is worse.
- **`yaiba cal` exists because a calendar arrives as a file.** `:cal` sets
  one thing at a time, which is right for a keyboard and useless for a
  year of company shutdown days. The CLI is a *client* of
  `PUT /api/calendar` — same one-writer rule `mcp` and `gcal` follow — and
  `--file` posts the whole map in **one** request. That is not only about
  typing: the route validates every date before it writes any of them, so
  a typo on line 40 changes nothing, where fifty requests would leave the
  calendar halfway and no way to tell how far.
  - The file format is two fields and no library. The split is on the
    **first** comma or tab so a name may contain a comma
    ("Christmas Eve, half day"); a leading BOM is stripped, because Excel
    writes one and the first date otherwise arrives as
    `\u{feff}2026-01-01` and is refused with a message that reads as
    nonsense.
  - **Forgiving, but not silent.** A line with no date in front of its
    separator is dropped and a date written twice keeps its last name —
    refusing the file over either would be the worse failure, since it
    usually came out of somebody else's spreadsheet. What is not
    acceptable is printing the same sentence a clean file prints: the
    count is the size of the map that was sent, so `parse_day_file`
    returns what it lost beside the lines it kept and the count carries
    it, `3 days marked off. (2 lines skipped, 1 date repeated)`.
  - `week` is parsed client-side and `region` is not, and the asymmetry is
    deliberate: the API takes only the mask, so the words have to be
    resolved somewhere, while the *list of regions* belongs to the build
    that knows them and its refusal already names them. Second copies of
    either would be the thing that goes stale.
  - `WEEK_WORDS` therefore exists twice — Rust for the CLI, TypeScript for
    `:cal week` — because the client is a separate program. What keeps the
    two from drifting into two behaviours is that the **word never goes on
    the wire**; both send the mask. Adding a word means adding it in both,
    and both are pinned by tests.
- **A globally installed `yaiba` will answer instead of the one you just
  built.** `~/.cargo/bin/yaiba` is on `PATH`, so verifying a CLI change
  from a worktree by typing `yaiba cal …` runs the *released* binary and
  reports a subcommand that does not exist — or worse, silently runs an
  older version of one that does. Invoke the absolute path to
  `target/debug/yaiba.exe`, or `cargo run -p yaiba --`. This cost a
  confusing half-hour on the `cal` subcommand: the string was visibly in
  the freshly linked binary while `--help` kept insisting there was no
  such command.

### `runKey` is the command layer, `onKey` is the event

`App.tsx` splits the keyboard in two. `onKey` is about the *press* —
which overlay owns the keyboard, the modifiers, `NORMALIZE`, the
pending-key buffer that makes `dd` and `gp` two presses of one command,
and the count. `runKey(cmd, count, counted)` is about the *command*, and
is the whole 470-line switch.

The split exists so something other than a keyboard can ask for a
command, and the row menu is that something. Consequences worth knowing:

- **A menu item is the key it advertises, not a copy of it.** Items carry
  a `runKey` string and nothing else, so a refusal — a locked cell under
  `:asof`, a summary's plan, a blocked move — happens once, in the place
  it always did. This is the bargain `commitOwner` and `commitDate`
  already make with the `:` line, one level down.
- **`counted` is not `count > 1`.** `1gg` and a bare `gg` both mean row
  one; `1G` means row one where `G` means the last. Only the *presence*
  of a typed count separates them, which is why it is a third argument
  rather than something inferred. It was `match?.[1]` before the split,
  reading the regex from inside the switch.
- **`liveCursor()` reads the ref, not the memo.** Both layers need it and
  the memo is a render behind — see the burst-typing note under the
  cells section.
- **A new overlay must decline in `onKey`.** `rowMenu` sits with
  `showProjects` / `picking` / `pickingOwner` at the top; a panel that
  runs its own input and forgets that line gets every keystroke twice.
- **And having declined, it must guarantee it can hand the keyboard
  back.** That line makes the app answer *nothing* while the panel is
  up, so focus leaving the panel is a keyboard that is simply dead —
  there is no handler left anywhere to hear `esc`, and the only way out
  is the mouse. `RowMenu` was reachable that way: thirteen buttons, and
  the fourteenth `Tab` landed on `<body>`. Trapping `Tab` fixes the
  route; `onBlur` closing the panel when focus lands outside it is the
  invariant, and is what a new overlay should copy. Test it by tabbing
  past the last control, not by tabbing once.

### `>>` shifts a block one level, not one level each

`nestMoves` (web `commands.ts`) is the whole decision and
`check-nest.ts` holds it to it. The rule is that a selection keeps its
shape: every row moves by one level and the block comes out the block it
was.

The bug it was extracted for is what a per-row answer looks like. The
loop asked "which is the nearest preceding row at my level" of the
**pre-edit** tree, once per selected row — and for the second selected
sibling that row is the first selected sibling. Three siblings therefore
came out as a staircase, `B` under `A`, `C` under `B`, `D` under `C`,
one level deeper per row. Every individual answer was right; the block
was destroyed. Same shape as the drop line reading its side out of
`dropOrder` rather than inferring it: the honest question is about the
gesture, not about each row in turn.

Two exclusions are what make it uniform, and both name a row that is
**already travelling**:

- **A selected row inside another selected row is skipped.** It moves
  with its ancestor, so re-parenting it too would take it down twice on
  `>>` — and on `<<` would leave it behind as its parent's new sibling,
  which is the same block taken apart from the other side.
- **A selected sibling is not an anchor.** It is going wherever we are
  going, so the anchor has to be a row that stays put. Where there is
  none — the block already starts at the top of its own level — *every*
  row refuses. The first version had the first row refuse and the rest
  pile into it, which is the staircase again, one row shorter.

`rows` is the list as drawn, so an anchor is always something on screen;
`parents` covers every task, because an ancestor or a grandparent may be
folded away while the row acting on it is not. And the walks are bounded
against a parent loop, which two peers can close concurrently — same
bargain the renderer makes.

**A selection can move in part, and then it is said out loud.** The
first child of a parent selected with two of its later siblings shifts
the two and leaves the one — one refusal inside a gesture that otherwise
worked, which is the silent half-landing `pasteCells` exists not to be.
So `nestMoves` returns the count of rows that stayed rather than leaving
`App` to derive it from `moves.length`: a **carried** descendant is
neither a move nor a row that stayed, so that subtraction is wrong by
exactly the rows the exclusions above are about. A shift that lands
whole stays quiet — the indents are the message.

### The row menu is bounded by a rule, not by taste

`rowMenu.ts` holds the table and the argument; `check-rowmenu.ts` holds
it to it. **An item belongs there exactly when the mouse cannot already
reach the action, and every item names the key it runs.**

The failure this guards against is not someone adding a bad item — it is
someone adding a *direct gesture* and never coming back to delete the
menu entry it made redundant. So the check is against `DIRECT_GESTURES`,
a list in the same file: add a gesture to `TaskList` or `Gantt`, add its
command there, and the check tells you which menu item to drop. Skip
that step and the build fails rather than the menu quietly offering the
same thing twice in two places that will drift.

Two smaller things the check also pins, both of which have already been
got wrong once by hand: the hint has to *be* the command (a menu that
says `gp` and runs `gP` is worse than no hint), and `dd` / `s` / `u` have
to stay on it, since those three are the gap the menu was added to close.

**An item with one action *is* the row.** The hit target used to be the
key printed at the right end, which asked the pointer to aim past the
sentence it had just finished reading — the one thing a context menu
exists to spare it. So a one-action item renders as a single row-wide
`<button>`, and only the two-way items (priority, progress, nesting)
keep an inert label with two targets beside it, because a row that meant
both `>>` and `<<` would have to pick one. The consequence for anyone
adding an item: `RowMenu` walks the flat `WALK` list with
`at = walked + 1; walked += item.actions.length`, which is what keeps
the two branches in step and the lit element's `id` equal to what
`aria-activedescendant` names. That arithmetic holds for any number of
actions; what stops at two is `MenuItem.actions`, typed
`[MenuAction] | [MenuAction, MenuAction]`, and `check-rowmenu.ts`
asserting that a two-action item labels both sides. Widening that type
is the change that needs a third *layout*, not a third index.

**Labels are data, so `check-i18n.mjs` cannot see them by scanning call
sites.** It reads `label:` out of `rowMenu.ts` the way it already reads
`head:` / `title:` out of `dateColumns.ts`. Without that line the entire
menu ships in English inside a `ja` UI and nothing says so.

**There is no API to open the browser's own context menu.** A page can
only decline the event, which is what `⇧` does on a row — so an item
*inside* our menu could never offer it, and the footer says where it
went instead. Only rows and bars call `preventDefault` at all.

### The drop line is answered by the drop

`planDrop` in `App.tsx` runs `dropOrder` — the same function
`onDropRow` runs, over the same tasks — and reads the side out of the
order it returns. It does not decide which way the pointer is
travelling and infer from that, and the reason is worth keeping: the
inference is wrong exactly where nobody can check it. Dragging
*downwards* onto a sibling, the row's removal shifts the target up and
the row lands **below** it; dragging downwards onto a row at another
level, it takes the target's slot and lands **above** it. Same
gesture, opposite answers. Same rule as the gantt's move preview
clamping at `earliestStart`: a preview that disagrees with the commit
is worse than no preview.

`null` is "draw nothing", and it deliberately does not stop the drop.
A drop onto itself or into its own subtree, or any drop at all while
`:sort` is not `manual`, still runs and still says why in the status
line — silence is not an explanation, and `:sort manual` is the part
worth learning.

The line is placed from a measurement (`.row__lead`'s `offsetLeft`,
read once per row the drag crosses), not from the level times an
indent constant. It is indented because a drop takes the target's
*level* as well as its slot, and the first version of that sum — four
column widths and five flex gaps restated in CSS — was 14px wrong and
would have stayed wrong silently.

### A phone is the same app with less room and a fatter pointer

Not a second stylesheet and not a second component tree. Two questions
are kept apart on purpose, and conflating them is the mistake to avoid:
**room** is a width (`NARROW_PX` in `narrow.ts`, `@media (max-width:
720px)` in `styles.css`, and `check-mobile.ts` fails the build when the
two disagree), while **pointer** is `@media (hover: none)`. A narrow
desktop window gets one pane and the bar because those are about room; it
keeps every hover affordance, because those are about the pointer.

- **`shownView` is derived, `view` is stored.** At narrow width `split`
  cannot render, so the panes read `narrow && view === "split" ? "list" :
  view`. Nothing writes the stored value from a phone except `<tab>`,
  which on narrow toggles list/chart — a third state you cannot see is a
  key that looks broken. So a phone visit does not cost the desktop its
  split.
- **The bar is keys, the row menu is rows.** `TouchBar` hands `runKey` a
  command string and owns no behaviour, the same bargain the row menu
  makes; `check-mobile.ts` asserts every `data-cmd` is a case `runKey`
  answers, and that none of them is a row action. The one allowed
  overlap is an item the menu itself flags `global` — `undo`, because a
  phone with an empty plan has no row to long-press and undo would
  otherwise be unreachable. Adding a per-row key to the bar makes a menu
  item redundant, which is what `check-rowmenu.ts` exists to catch.
- **The bar unmounts while you type.** A press routes through `runKey`
  and so bypasses the line in `onKey` that stands the keyboard down for
  an overlay; tapping `o` with a draft open would discard what is being
  typed, a state no keyboard can reach. It is gated on the same three
  modes `onKey` declines on.
- **HTML5 drag-and-drop is gone, and cannot come back.** Touch never
  fires `dragstart`, so the row reorder simply did not exist on a phone.
  The pointer path replaces it, started from `.row__grip` because a
  press that moves anywhere else is a scroll. It hit-tests with
  `document.elementFromPoint` for the reason the gantt already documents
  — touch and pen implicitly capture on the element that got
  `pointerdown`, so `e.target` at release is always the grip — and it
  listens for `pointercancel`, which is what a phone sends instead of
  `pointerup` when the gesture becomes a system scroll.
- **`--row-h` is raised on `.pane--list`, not on `:root`.** `ROW_H = 26`
  in `Gantt.tsx` is a JS constant placing every bar, dependency path and
  progress vertex; CSS rows at 40px against an SVG at 26px puts each bar
  out by 14px times its row index. The two panes are never on screen
  together at this width, so the list gets the taller rows alone. A
  custom property substitutes where it is *declared*, so `--pane-head`
  is restated in the same rule.
- **Anything that instructs the user must be possible on the device.**
  Two came out of driving the real thing: the status line's keybinding
  hint is `nowrap` and 422px wide, which made the whole shell scroll
  sideways at 390px *and* told a phone to press `j/k`; and the row menu's
  footer offers `⇧ right-click` to a device with neither. Both are
  `display: none` in the phone layer.
- **The insets are opt-in.** `env(safe-area-inset-*)` computes to 0
  unless `index.html`'s viewport meta carries `viewport-fit=cover`, so
  every rule spending them looks right on every device without a notch.

Reach is not a code question: `--host 0.0.0.0` has always existed, there
is no authentication anywhere in the API, and the answer is a trusted
network (Tailscale). Verified on this machine — `http://<tailnet
ip>:8202/api/state` answers with no credential, which is the fact the
flag's own help text is warning about.

**Binding is not reachability, and on this machine it was not.** The sync
endpoint's startup firewall dialog — the one the relay-only section
covers — writes **block** rules for the executable when it is answered
with anything but allow, inbound TCP *and* UDP, private and public
profiles. `~/.cargo/bin/yaiba.exe` and several worktree debug binaries
all carry them here. So `--host 0.0.0.0` binds, the server answers
`localhost` and its own tailnet address from *this* host, and a phone
gets nothing — which is the one thing a local probe cannot tell you,
because loopback never crosses the filter. Check
`Get-NetFirewallRule -Direction Inbound | Where-Object DisplayName -like
'*yaiba*'` before believing a reachability claim, and remember block
beats allow: the old rules have to be removed, not out-voted. The README
carries the scoped fix (allow TCP 8188 from `100.64.0.0/10`, the CGNAT
range every Tailscale address lives in).

### Verifying UI changes by hand

`cargo make check` will not catch any of the above — every interaction
bug listed here passed CI.

- **Disable browser extensions that bind keys first.** SurfingKeys
  captures keystrokes on `localhost` and the symptom is
  `defaultPrevented=true` with the app's handler never running, which
  reads like a focus bug and is not one.
- **Automation screenshots are scaled from CSS pixels.** Derive the
  factor from the screenshot width over `innerWidth`, and confirm it
  with a hover probe (`document.querySelectorAll(':hover')`) before
  driving a drag — a few pixels off silently lands on the resize grip
  instead of the bar.
- **Re-measure between gestures.** Committing an edit reflows the
  schedule, so coordinates captured before it point somewhere else
  after.
- **Synthetic events need real gaps.** The drag effect installs its
  listeners after React commits; firing `pointerdown` and `pointerup`
  back to back in one tick misses them. Real input never does this, so
  a failure here is the test's, not the app's.
- **A driven click splits `pointerdown` from `mousedown`; a real one
  does not.** Automation dispatches them as separate tasks, so React
  renders in between and any bug that needs the two batched together
  disappears — a picker that keeps the previous cell's month passed a
  full click-through by hand and only reproduced from
  `el.dispatchEvent(pointerdown); el.dispatchEvent(mousedown)` in one
  statement. "Could not reproduce with the mouse" is not evidence
  against a batching claim; dispatch the pair yourself before deciding.
- **Type at a person's speed, or a controlled input will pass a test it
  fails in use.** `page.keyboard.type` and `tab.type` at their default
  delay put every character in before React flushes a passive effect, so a
  field whose `useEffect` writes back over the caret behaves *perfectly*:
  the effect runs once, after the last keystroke, when the value it would
  paste is already what you typed. At 150ms a gap the same seven
  characters produced `#cccc00077` on the very first try. This is the
  opposite failure to the batching one above — there, automation splits
  what a mouse fuses; here, it fuses what a keyboard splits — and both
  mean the harness, not the app, decided the result. Any check of a
  controlled field has to be typed with a delay and read *between*
  keystrokes, not only at the end.
- **A locked screen looks exactly like an app that ignores you.** With
  the machine locked — or the window minimised, or the tab in the
  background — an injector that goes through the OS has nowhere to
  deliver to. Screenshots keep arriving over CDP and look flawless,
  because that path does not care. So the two readings to tell apart are
  `document.visibilityState === "hidden"` with a keydown listener
  recording nothing, against a real bug in the app.
  `document.hasFocus()` does not separate them — it reported `true`
  throughout. Arm the listener before believing any negative result:

  ```js
  window.__keys = [];
  window.addEventListener("keydown", e => window.__keys.push(e.key), true);
  ```

  **Scope that conclusion to how your keys are delivered.** Empty
  `__keys` means the harness rather than the app *when the injector goes
  through the OS*, which is what a screenshot-and-click driver does. A
  CDP or Playwright dispatch aimed at a page reaches it whether or not it
  is visible, so there an empty `__keys` really is worth investigating —
  check the injector, and that you targeted the frame you think you did,
  before blaming either side. Dispatching a synthetic `KeyboardEvent` at
  `window` from inside the page bypasses the question entirely and is the
  cheapest way to exercise the key handler when the screen is not
  available.

  A page that was hidden *before it ever rendered* has a second tell:
  `#root` is still empty, because the first render was skipped along with
  everything else. Useful when you see it, but not part of the signature
  — a page that rendered and was then hidden keeps its DOM, so a
  populated `#root` rules nothing out.

  This is the trap that produced a wrong bug report on #75: a keystroke
  that was never delivered got read as the app losing a visual selection,
  and the note that went in here first claimed bursts of keys outrun
  React. They do not — `App.tsx` mirrors the mode, cursor and anchor into
  refs that every handler reads and writes synchronously, so a burst
  cannot see a stale render. What actually collapsed the selection was
  the `:` command path reading the *memoised* selection instead, which is
  the bug fixed in #75.

### Re-recording the README's demo gif

`cargo make demo-gif` records `assets/demo.gif` end to end — it starts a
release binary on a scratch `YAIBA_DATA_DIR`, seeds a plan over the API,
drives Chromium under playwright, and encodes. `cargo make demo-shots`
runs the same storyboard and writes one PNG per beat to
`target/demo-shots` instead, which is the loop for changing it; the
encode is the slow part and you rarely need it to see whether a beat
lands. Everything lives in `tools/demo/`, with its own `package.json` so
that `web-build` never installs a browser driver.

**Prerequisites: `bun`, `node` and `ffmpeg` on `PATH`.** The first two
are already what the web bundle needs; `ffmpeg` is the encoder and is
the one thing neither task can install for you — `demo-gif` says so and
stops if it is missing, and `demo-shots` never reaches it.

**The first run on a machine also downloads a browser** (~150MB), and
both tasks depend on `demo-deps`, which is where that happens. The
dependency there is `playwright-core` precisely *because* it downloads
nothing on install — that is what keeps a browser out of every release
build — so the browser is a second, explicit step:

```sh
cd tools/demo
bun install
node node_modules/playwright-core/cli.js install chromium   # no-op once present
```

Only needed if you run `node record.mjs` by hand; `cargo make demo-gif`
and `cargo make demo-shots` both run it for you. Skipping it fails inside
`chromium.launch` with a message about an executable path, so
`record.mjs` catches that one and says this instead.

The first gif was recorded by hand and nothing said how, which is why it
could not be updated when the UI grew past it. That is the point of the
task, so keep it working:

- **Run the recorder with `node`, not `bun`.** Playwright speaks CDP over
  extra stdio pipes on fd 3 and 4, and bun's `child_process` does not
  carry them. The browser launches, nothing ever connects, and it fails
  three minutes later with a launch timeout whose message points at the
  browser rather than at the pipe.
- **Capture frames, not video.** `recordVideo` writes VP8, and on a
  motionless screen VP8 still changes a pixel or two everywhere — which a
  gif cannot collapse, since it only knows "identical". The first take
  came out at 6.2MB, five of them compression noise over a screen where
  nothing was happening. `Page.startScreencast` with `format: png` gives
  the real pixels and only emits on paint, and the same storyboard
  encodes to about 600KB. The frames carry their own timestamps, so the
  gif ships variable delays rather than being resampled to a constant
  rate.
- **That last property stopped holding when the blade got effects.** A
  take used to be barely a hundred distinct pictures, because the UI
  painted on state changes rather than on a clock. A CSS animation *is*
  a clock: the 500ms shell wipe comes back as 32 frames about 10ms
  apart, and the storyboard has six such bursts now. A gif carries a
  delay per frame and the format's own floor is 10ms, so every one of
  them shipped — 289 frames and 1.7MB, against 109 and 610KB before.
  `MIN_GAP` in `record.mjs` drops frames closer together than 22ms,
  which is invisible at that speed and gives most of the difference
  back. It cannot touch a still beat, since those are one frame each
  already. Budget accordingly: a beat that *animates* costs frames on
  this scale, a beat that merely holds costs one.
- **Super mode is a different order of expense again, and it is the
  number to know before adding to that section.** Every other effect is
  a burst that ends; super mode's ambient half — the aurora, the roll,
  the flicker — never does, so the compositor paints for as long as the
  mode is on, and each of those frames differs over the *whole* screen
  rather than inside the box around a changed row. `diff_mode` has
  nothing to leave out: **about 48KB per frame, against 3KB for one in
  the rest of the take.** The first cut of the section ran fourteen
  seconds of super mode against a 55ms floor — 18 frames a second,
  already well short of `MIN_GAP` — and that stretch alone came to 9MB
  of a 10MB gif.
  That per-frame figure is a floor — a smaller palette, `hqdn3d`'s
  temporal denoise and posterising before `palettegen` were each tried
  and none of them moves it, because the drift is a level or two on
  nearly every pixel rather than noise in a few. The only knob is how
  many frames the section gets, which is what `pace` is: the storyboard
  marks `pace.stroke()` around the half-seconds where something is
  actually being drawn and `pace.drift()` over the rest, and `thin`
  reads the per-window floor. The take ships at about 4.9MB with ten
  seconds of super in it; that was a deliberate call, and it is the
  budget to spend against rather than one to quietly double.
- **Neither capture path draws the cursor**, so a mouse beat needs a
  pointer drawn into the page. Without one the divider slides with
  nothing touching it, which reads as an animation rather than a drag.
- **`⏎` on a new row opens the next one.** `o`, type, `⏎` leaves you in
  insert mode with a fresh draft, so a storyboard that carries on
  pressing normal-mode keys types them into a task title. `esc` is what
  commits and stops.
- **The drag leaves the grip holding the keyboard,** which is the
  behaviour `README.md` documents — so `h` / `l` move the divider, not
  the cell cursor, until something else takes focus. Click a row after
  dragging.
- **The gantt pane follows the cursor, and only the cursor.** An edge
  that moves a bar a fortnight out does not scroll the pane, because the
  effect is keyed on the cursor and the cursor did not move. `k` then `j`
  is the cheapest way to ask it to look again.
- **A pin that lands later than the scheduler's placement adds slack
  upstream**, and the critical path goes from magenta to nothing.
  Correct, and worth avoiding in a take: the calendar beat picks a
  planned *end* on a leaf instead, which extends the chain rather than
  loosening it.
- **The storyboard is a keybinding consumer like any other.** A key whose
  meaning moves — `x` off "done" and onto the cell, `V` off cells and
  onto rows — is a key the take may be pressing for the old reason. It
  will not fail; it will record the wrong thing. `demo-shots` after a
  keymap change is cheap, and is the only thing that catches it.

### Traps in the worktree loop itself

**`renri remove` can half-succeed.** A `cargo run` launched from a
worktree leaves `target/debug/yaiba.exe` running after the parent is
stopped — process-tree kills do not always reach it — and Windows then
refuses to delete the directory. `renri remove` forgets the workspace in
jj and *then* fails with `os error 5`, so the worktree is gone from
`jj workspace list` while its files are still on disk, and `renri prune`
reports nothing to prune. Kill the server first:

```powershell
Get-Process | Where-Object { $_.Path -like "*wt*<name>*" } | Stop-Process -Force
```

Drop the `| Stop-Process -Force` to see what it would kill first — the
pattern matches on the executable's path, so a second worktree with a
similar name is worth a look before the pipe.

**`jj commit -m` overwrites a description you already wrote.**
`jj describe -m "…"` sets the description of the working-copy commit;
`jj commit -m "…"` sets it **again** and then starts a new commit. Doing
the second after the first means the message you wrote is gone and the
changes you meant to separate are one commit — silently, since both
commands succeed. It happened on #75: a carefully written feature commit
came out labelled as the small fix that followed it, and was only caught
by reading `jj log` after the push.

Use `jj describe` then `jj new` (two steps, and `jj log` in between shows
what you are about to get), or `jj commit` alone with no prior
`describe`. Related: `jj git push` does **not** advance a bookmark onto a
new commit — `jj bookmark set <name> -r <rev>` first, or the push reports
"Nothing changed" while your work sits unpushed.

Everything in this subsection is general jj / renri behaviour rather than
anything about yaiba, so its durable home is the `pj-base` template that
owns the worktree section above; it is written here because that is where
it was learned, and should move upstream when those templates are next
touched. The browser-input note under *Verifying UI changes by hand*
stays put — it is about this app's own harness and keybindings.
