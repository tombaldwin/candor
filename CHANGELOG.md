# Changelog — candor (umbrella)

This is the umbrella repo: the **adoption and integration surface** over the engines — the drop-in CI
workflows (`adopt/`), the IDE and agent-loop clients (`integrations/`: GitHub Action, Claude Code hook,
VS Code and JetBrains LSP clients), the effects-fingerprint (`fingerprint/`), and the family docs
(`BACKLOG.md`, `TESTING.md`, the case studies). It is **not a versioned release artifact** — it pins the
engine versions it targets, so this changelog is **dated**, most recent first. Engine contract history lives
in [candor-spec's changelog](https://github.com/tombaldwin/candor-spec/blob/main/CHANGELOG.md); each engine
keeps its own.

## 2026-12-01 — 0.44.3 family patch (released 2026-12-01 as 0.44.3)

`ENGINE_PIN` moves to 0.44.3, so `candor update` and the Homebrew formula fetch the engines this cut
published: candor-rust's hedge lanes, which add `Unknown` where the scanner could not read a module or
where a glob import inside a function body may supply a name it resolved elsewhere. The other engines
are version-only.

- Release tooling: `release-stage.sh` now bumps `crates/candor-rust-typer` (its Cargo.toml and its own
  Cargo.lock entry), and `release-preflight.sh` [6b] fails when the typer, its lock entry and candor-scan
  disagree on the version. `--typer-oracle` refuses any hand-off whose writer is not candor-scan's exact
  version, and 0.44.2 needed the typer bumped by hand.
- Pins move to the published 0.44.3: `ENGINE_PIN`, the `adopt/` java and agents pins, the VS Code extension (its own version and
  `candorTsVersion`) and the JetBrains `candorTsVersion` / `candorJavaVersion`.

## 2026-11-30 — 0.44.2 family patch (released 2026-11-30 as 0.44.2)

`ENGINE_PIN` moves to 0.44.2, so `candor update` and the Homebrew formula fetch the engines this cut
published: candor-rust's R2121 fix (a consumer chaining an incomplete producer report keeps the
`Unknown` hedges it has over a complete one) and candor-swift's R2094 fix (the floor hedge no longer
depends on hash order). No change to the umbrella's own surface beyond the pins.

- Pins move to the published 0.44.2: `ENGINE_PIN`, the `adopt/` java and agents pins, the VS Code extension (its own version and
  `candorTsVersion`) and the JetBrains `candorTsVersion` / `candorJavaVersion`.

## 2026-11-28 — 0.44.1 family patch (released 2026-11-28 as 0.44.1)

`ENGINE_PIN` moves to 0.44.1, so `candor update` and the Homebrew formula fetch the engines this cut
published: the rust and swift floor lanes (silences the compiler differentials found on 0.44.0 are now
charged or disclosed per site) and candor-swift's no-execution fix (a scan runs nothing from the scanned
tree). The umbrella's own change in this cut is the two compiler shadow differentials,
`bin/swift-index-diff.py` and `bin/rust-ra-shadow.py`, described in the entries below.

- Pins move to the published 0.44.1: `ENGINE_PIN`, the `adopt/` java and agents pins, the VS Code extension (its own version and
  `candorTsVersion`) and the JetBrains `candorTsVersion` / `candorJavaVersion`.

## 2026-11-28 — rust-ra-shadow R0: the shadow tool no longer lets the scanned tree choose what runs

- Defect (rust-real-typer-design §2.1): `cargo metadata` and ra's cargo load run binaries the TREE names (`.cargo/config.toml`
  `build.rustc-wrapper` and `build.rustc`, a rust-toolchain `path =` toolchain via the rustup proxy) and write Cargo.lock into it.
  Now `plan()` resolves the user's toolchain to absolute paths, runs `cargo metadata` from a neutral cwd over a symlink farm
  (the tree's `.cargo` and rust-toolchain files left out, Cargo.lock copied in) under a scrubbed env, and writes the
  rust-project.json itself; the arm loads that and refuses a directory holding a Cargo.toml. `meta.json` records `plan` and
  `tree_written` (empty on all 37 corpus entries). The tree's own cargo config is no longer read (a vendored or patched tree
  resolves from the user's cache or `--online`); `plan.config_dropped` says when something was dropped.
- Same lane: `--target`/`run --target` types std under the configuration's cfg (was the host's); `--local-roots` makes
  non-member crates `dep` (ra marks every crate of a project json local: tokio walked 103,014 sites and 2.0 GB, now 11,843 and
  1.06 GB); a function-like proc-macro call is outcome `procmacro` and detector D5 (the `unexpanded` channel never fired on it).
  Derive and attribute proc macros are not detected. ra's cargo load made each `build.rs` a crate; the project does not.
- Calibration (`--selftest --ra BIN --ra-old BIN`, 75 ok, 0 FAIL). RED with the old path, then green:
  `rustc-wrapper` old metadata 3 markers + Cargo.lock written, old ra load 9 markers; `build.rustc` 3 / 9; rust-toolchain `path`
  4 / 1; `RUSTC_WRAPPER` in the process env 4. New plan and arm: 0 markers, tree untouched, std call sites resolved (live load).
  `[env]` wrapper, runner, linker, build.rs and proc-macro seeds read 0 on the old path too (guards only). Old-arm RED for D5,
  locality and std-per-configuration is in the selftest.
- Corpus (37 entries, old tool + arm vs new, same candor-scan arm): (A) and (B) totals identical on every entry; detectors
  identical (deps full 33, metadata-failed 4); site counts identical except the 6 entries whose `build.rs` ra used to walk.

## 2026-11-28 — rust-ra-shadow: rust-analyzer as a shadow differential beside candor-scan (no product change)

- `bin/rust-ra-shadow.py` + `tools/ra-shadow-arm/` (Phase 0 of the rust typer strategy, Fable review 2026-11-28). The ra arm
  (`ra_ap_*` 0.0.358, its own lock, outside candor-rust's workspace) loads a cargo project without building it and names every
  call site's callee; the tool diffs that against candor-scan's `--out` sidecar and report rows: (A) mis-binding on sites both
  resolve, (B) the concrete effects a UNION would add, each with its root ra edge, plus `fixture` (executed probe: exec,
  candor-scan solo/chained token and gate, ra with and without substitution), `reach` and `scip-reach` (the `rust-analyzer scip`
  alternative, no linking). Sinks are asked of the published candor-classify (`tools/ra-shadow-arm/classify-paths`), never a
  table. Four detectors, each seeded in `--selftest` and on the real binaries: a without-deps load (`cargo metadata` failed),
  a macro site charged to the wrong fn (the v3 prototype's e10/e11/e12/e2 fabrications), a cfg-false impl in ra's index, and a
  missing rust-src. The working copy keeps nested `target/` modules (a depth-blind ignore hollowed cc's `src/target/`).

## 2026-11-28 — `bin/swift-index-diff.py`: the compiler's index store as the swift resolver's test oracle

- New shared instrument `bin/swift-index-diff.py` (+ helper `bin/swift_indexstore.py`, a ctypes reader of libIndexStore that
  unions every unit of the store and counts stale files). It builds a Swift package, reads the index store and compares, per
  call site, the callee the compiler bound with candor-swift's `--out` call-graph sidecar and report rows: (A) sites both
  resolve to different callees, classified naming artefact / wrong target with an effect (silence or fabrication direction) /
  wrong target, pure; (B) every `dispatch:T.m` hedge, as statically resolved by the store, contradicted (the compiler's callee
  is not a member of T), function value, consistent dynamic dispatch, or no site; (C) first-hop concrete effects a caller row
  lacks with no `Unknown` and no `invisible`. Initialiser sites (no `calledBy`) are reported in their own block, and every
  `diff.txt` prints the comparison's boundary. Subcommands `run`, `diff`, `pool` (the pinned 17-package pool in
  `bin/swift-index-diff.pool.tsv`), `summary`, `locate`. Not in `fast-gates.sh`: its selftest runs `swift build`.
- `--selftest` has two layers. Layer 1 mutates a synthetic candor arm built from a fixture's own store: a seeded
  disagreement, a seeded silent drop, a hedged drop, a statically closable and a contradicted dispatch reason, and a clean
  pair. Layer 2 runs the real engine on the fixture, expecting the R2034, R2031 and R2001 shapes. If the engine fixes one,
  that line says SEED-STALE. Calibration: three injected comparator defects each turn the selftest red (`FAILED L1 seeded
  disagreement reported`, `FAILED L1 seeded drop reported UNHEDGED`, `FAILED L1 a dispatch reason naming the wrong type is
  CONTRADICTED`). Retro-rediscovery on the R2031–R2039 fixtures: 32/32 executed-silent cells flagged, 0 of 5 pure twins.

## 2026-11-28 — ⟨0.44⟩ family release (released 2026-11-28 as 0.44.0)

The umbrella ships the ⟨0.44⟩ engines: SPEC §4's `dispatchesOn` value now says the key names the abstraction that
declares the dispatched member, and the rust bound-dispatch and swift type-identity lanes landed under it. `ENGINE_PIN`
moves to 0.44.0 so `candor update` and the Homebrew formula fetch the engines this cut published. Umbrella changes
since v0.43.0 are in the dated entries below (shared lane instruments `bin/build-at.sh` and `corpus-ab.py --lower`,
the live chained swift corpus, `ci-watch` branch filtering), plus the macro and `Self::m` corpus censuses.

- Pins move to the published 0.44.0: `ENGINE_PIN`, the `adopt/` java and agents pins, the VS Code extension (its own version and
  `candorTsVersion`) and the JetBrains `candorTsVersion` / `candorJavaVersion`.

## 2026-11-26 — ci-watch judges the runs of the branch being verified, not every run at the sha

- `bin/ci-watch.sh` enumerated runs by commit sha, so after a fast-forward of `main` to a lane head it read the lane-branch run
  and main's run together: a red lane run (assert-audit on a rebase artefact) read NOT GREEN over a passing main, and a newer
  lane green shadowed a main red in the per-workflow dedup (a false green). It now judges runs whose branch is the repo's
  default branch (asked of `gh repo view`, or `CI_WATCH_BRANCH`), plus release/tag runs and runs with no branch recorded.
  Runs left out are printed on an `(other refs)` line with their count and how many were not success. `--selftest` seeds
  lane-red/main-green (OK), lane-green/main-red (NOT GREEN), lane-only (not OK) and the schedule, release, tag, PR and dispatch cases.

## 2026-11-25 — the chained swift corpus is live again, and the judge can tell (swift L0)

- The chained swift corpus behind R1455/R1865/R1866 was a hollow copy under the session scratchpad (every directory present,
  0 regular files). It is re-assembled at `~/.candor/corpus/swift-chained` (the corpus home: under `$HOME`, so neither the
  `/private/tmp` cleaner nor the per-user dirhelper reclaims it), 39 entries, 387 MB, pinned by `bin/corpus-census-swift.tsv`
  (HEAD sha, file count, in-pool closure size). `bin/corpus.sh --hollow-check` says ok on all 39 and HOLLOW on a seeded gutted copy.
- `bin/corpus-chained-swift/` holds the tools that were loose in lane scratch dirs: `mkpool.sh` (builds the pool and symlinks
  each entry's transitive dependency closure into `.build/checkouts`, so a `CANDOR_DEPS` chain actually joins; R700), `graph.py`,
  `chain.py`, `cachechain.py`, and `pool-scan.py` (scans each entry once chained, in dependency order, plus an unchained twin).
- `bin/corpus-chained-judge.py --report-swift CH UN POOL` and `--live-swift CH.json UN.json`: join liveness BY COUNT (rows whose
  `inferred`, `invisible` or `unknownWhy` differ from the unchained twin, or exist in one arm only). An entry with dependencies
  and 0 differing rows is DEAD-JOIN and listed; no live entry is `NOT A MEASUREMENT` (rc 3); NO-DEPS entries are neither.
  `--selftest` now seeds a dead, a partial, a live and a no-deps entry and is shown to fire on each.

## 2026-11-25 — two shared instruments for lanes (efficiency plan step 6)

- `bin/build-at.sh <repo> <commit>`: build candor-rust (candor-scan), candor-swift, candor-java or candor-ts at exactly
  one commit and print the artefact path. The tree is materialised from the commit's own objects into a fresh directory
  and checked (index equals the commit's tree, every file on disk hashes to the commit's blob), the target/scratch dir is
  private and fresh, the engine repo's working tree and worktrees are never touched, and a finished build is reused only
  after it re-hashes against its MANIFEST (a build of another commit in the slot is refused). Runs `disk-guard.sh`, uses
  `--no-daemon` Gradle, checks the jar's baked build id, and deletes its work dir. Ships with `bin/build-at.test.sh`
  (`build-at.sh --selftest`), which first reproduces the stale-artefact trap and is shown to fail under three seeded
  mutations of the script.
- `bin/corpus-ab.py --lower`: the no-unit-reads-lower question as a verdict with its own exit code (1 lower found, 3 not
  a measurement, 0 clean), over the existing `unit` key and the existing 3 / 3u / 3i / 3k loss classification. New pair
  mode over directories (`--pre-dir` / `--post-dir`). Existing outputs and exit codes are unchanged. Seeded effect,
  `Unknown`, `invisible` and `dispatchesOn` losses, a same-leaf-name decoy and a cross-file decoy are in `--selftest`.
- The VS Code extension's own version moves 0.42.0 → 0.43.0 to track the server it bundles (`candorTsVersion` 0.43.0);
  the 0.43.0 pin commit left `test-vscode.sh`'s manifest/README drift check red.

## 2026-11-19 — ⟨0.43⟩ family release (released 2026-11-19 as 0.43.0)

The umbrella ships the ⟨0.43⟩ engines. `ENGINE_PIN` moves to 0.43.0 and the scoped `ENGINE_PIN_TS=0.42.1`
(left by the broken candor-ts 0.42.0 npm package) is cleared, so `candor update` and the Homebrew formula
fetch one engine line again. Umbrella changes since v0.42.1 are in the dated entries below, plus:

- Pins moved to the published 0.43.0 releases: `ENGINE_PIN`, `ENGINE_PIN_TS` cleared, `adopt/candor.yml` (`CANDOR_JAVA_VERSION`), `adopt/candor-digest.yml` (candor-agents), and the VS Code / JetBrains `candorTsVersion` / `candorJavaVersion`.

- `bin/release-verify.sh` audits the umbrella release at `UMBRELLA_VERSION`, not at the engine line, so the
  weekly `release-audit` no longer looks for an umbrella release that never existed (it fails if
  `UMBRELLA_VERSION` falls behind the engines).

## 2026-11-14 — corpus-ab: lost `invisible` / `dispatchesOn` disclosures are loss buckets

- `bin/corpus-ab.py --buckets`: loss detection read `inferred` only, so a REMOVED row that carried only `invisible`
  (a disclosure naming an unanalysed dependency, no effects) fell into bucket 4 as harmless, and a CHANGED row whose
  `invisible` shrank was invisible to the loss overlay. New overlay buckets `3i` (`invisible` element lost) and `3k`
  (`dispatchesOn` join-key element lost), counted per element, so a duplicated row dropping one copy still counts.
  Numbering 1/2/3/3u/4 is unchanged; bucket 4 now means "no loss of any of these". Seeded selftest cases: removed
  invisible-only row, shrinking invisible, removed dispatchesOn-only row, plus grow/kept/no-disclosure controls (RED with
  the overlay disabled, 4 failures). Replay over a rust pre/post report pair: 4 `deblock::*` rows losing `invisible:[rayon]`
  with nothing replacing it, previously inside bucket 4 (50), now 3i = 4 (bucket 4 = 46).

## 2026-11-14 — A/B and preflight instruments: three false-OK paths closed

- `bin/ab-price.py --arms`: two arms whose call graphs are of DIFFERENT KINDS (report `calls` lists on one, a `--out`
  call-graph sidecar on the other) are no longer compared as a measurement. interfaceUnion routing differs between the
  kinds: on a java release bar 17 `hasEdgeConnecting` units read as `deny Unknown[native|reflect]` flips and the same
  452 jars gave 0 with sidecars on both arms. Both arms are now re-read from the report `calls` (direct-only if either
  has none), the output carries a `DIFFERENT KINDS` warning, and the graph line shows `MISMATCH-KIND->…`. Seeded
  selftest: the old per-arm pairing fabricates the flip, the new one does not.
- `bin/pubarm_cache.py fill` now stores each arm's `*.callgraph.json` sidecar beside the report
  (`<entry>.callgraph.json.gz`, sha in the meta, verified on read; `lookup_callgraph`), `--require-callgraph` fails an
  entry whose arm wrote none, and `status` counts the entries that have one. `ab-price --arms` reads a cache dir's
  sidecar (an edited one is refused, not dropped). Entries filled before this have none: refill them (same `--cmd`,
  so the cache key is unchanged for java's `--json {outdir}/r.json`, which already writes the sidecar).
- `bin/version-moved.sh` ([4b]) no longer trusts the clone's local tags: it asks `origin` (`git ls-remote`, nothing
  fetched) and FAILS when a newer release tag exists remotely, naming the `git fetch --tags` to run. An unreachable
  origin fails too; `CANDOR_VM_NO_REMOTE=1` is the explicit offline opt-out and prints a warning rather than a pass
  (R1718: stale clones, newest tag v0.40.17 with 0.41.x published, gave a false OK for rust).
- `bin/version-moved.sh` no longer passes having compared nothing: an engine in the cut that is not a git clone under
  `CANDOR_ROOT` FAILS (it used to print `⊘ not a git repo` and exit OK, which is what an umbrella worktree got), and a cut
  in which no engine was judged at all FAILS (`compared ZERO of N`). `CANDOR_VM_ALLOW_EMPTY=1` is the explicit opt-out and
  prints a warning that it is not a pass. Seeded in its selftest and through the real preflight in `release-test.sh`.

## 2026-11-13 — release-ladder fixes from the ⟨0.42⟩ cut

Three defects the 0.42 cut hit in the ladder itself (the candor-swift and candor-spec halves are in those repos):

- `release-preflight.sh` [13] packs candor-ts, unpacks the tarball elsewhere and runs its bin (`bin/_pack_smoke.sh`, seeded
  selftest in `fast-gates.sh`). candor-ts 0.42.0 reached npm without `env.mjs` and could not start; `release.sh` step 0 runs
  preflight, so this now gates the publish.
- `release.sh` step 6 waits for the npm TARBALL to download (`rs_wait_npm_resolvable`), not only for the metadata, before the
  IDE pins are pushed; the registry CDN 404'd the tarball for about five minutes after the metadata resolved.
- `release-verify.sh`'s live `npx candor-ts` smoke runs `ENGINE_PIN_TS` when it is ahead of the family version, the version
  users are served, instead of the family version.

## 2026-11-13 — candor-ts 0.42.1 (released 2026-11-13 as 0.42.1)

The first ⟨0.42⟩ front door. The family engines were published at 0.42.0, but `candor-ts@0.42.0` reached npm
without `env.mjs` and does not start (`ERR_MODULE_NOT_FOUND`), so no umbrella was cut at 0.42.0. This one pins the
family line at 0.42.0 and candor-ts at 0.42.1 (`ENGINE_PIN_TS`), and the VS Code and JetBrains clients bundle
candor-ts 0.42.1. The 2026-11-12 entry below describes the rest of what this release carries.

- Pins: `ENGINE_PIN_TS="0.42.1"` (the family `ENGINE_PIN` stays 0.42.0); VS Code and JetBrains `candorTsVersion` → 0.42.1.

## 2026-11-12 — ⟨0.42⟩ family release (engines released 2026-11-13 as 0.42.0; the umbrella ships it as 0.42.1)

`ENGINE_PIN` moves to 0.42.0 so `candor update` and the Homebrew formula fetch the engines this cut
published (spec ⟨0.42⟩: co-path units, result-moving switches, `dependencySources`). The umbrella's own
changes since 0.41.3 are release and measurement tooling:

- `bin/release-preflight.sh` [4b] + `bin/version-moved.sh`: an engine whose source changed since its last
  release must report a version string that moved (SOUNDNESS R1670 — an old consumer reads a co-path split
  producer's calls as absent under an unchanged version string).
- `bin/ab-price.py` arms mode: every 1→0 gate flip per unit, including `deny Unknown[<class>]`, judged on
  the union of a qual's rows and across the ⟨0.42⟩ co-path disambiguator, plus a JOIN-KEY LOSS column
  (`dispatchesOn`/`invisible` shrinking on rows that keep `Unknown`) — SOUNDNESS R1679.
- `bin/corpus-ab.py` takes a machine-wide lock; `bin/corpus-chained-judge.py` refuses a dead join;
  `bin/ci-watch.sh --wait` is single-instance and reads a rate-limited verdict as BLOCKED, not red;
  `bin/corpus.sh` prints the whole panic site of a crash finding; `bin/swift-relbar-audit.py` added.
- Pins → 0.42.0: `ENGINE_PIN`, `adopt/` (java, agents), the VS Code and JetBrains clients (ts, java); the VS Code
  extension's own version moves 0.41.0 → 0.42.0 to track the server it bundles.

## 2026-11-06 — family build bump (released 2026-11-06 as 0.41.3)

No change to the umbrella's own surface — `adopt/`, `integrations/`, `fingerprint/` and the
family docs are as they were. This entry exists because a release with no notes of its own
used to be published under the PREVIOUS release's notes; `ENGINE_PIN` moves to 0.41.3 so
`candor update` and the Homebrew formula fetch the engines this cut published (the change is candor-java's: SOUNDNESS R1461); the `adopt/`
workflows and the VS Code / JetBrains clients pin 0.41.3.
The VS Code extension's own version moves 0.40.1 → 0.41.0 so it tracks the server it bundles
(major.minor), which its test requires; it had stayed at 0.40.1 since the 0.41 line began.

## 2026-11-05 — family build bump (released 2026-11-05 as 0.41.2)

No change to the umbrella's own surface — `adopt/`, `integrations/`, `fingerprint/` and the
family docs are as they were. This entry exists because a release with no notes of its own
used to be published under the PREVIOUS release's notes; `ENGINE_PIN` moves to 0.41.2 so
`candor update` and the Homebrew formula fetch the engines this cut published; the `adopt/` workflows and the VS Code / JetBrains clients pin 0.41.2.

## 2026-11-04 — family build bump (released 2026-11-04 as 0.41.1)

No change to `adopt/`, `integrations/` or `fingerprint/`. `BACKLOG.md` records the field case's 0.41.0 trial of `accept`
lines and its three follow-ups, which this cut's engines fix. `ENGINE_PIN` moves to 0.41.1 so `candor update` and the
Homebrew formula fetch the engines this cut published; the `adopt/` workflows and the VS Code / JetBrains clients pin 0.41.1.

## Unreleased

## 2026-11-03 — the 0.41.0 family release: accept lines for known policy violations (released 2026-11-03 as 0.41.0)

- **`candor accepts` reaches every engine; `candor accept` is the same usage error the engines give.** SPEC ⟨0.41⟩ §6.2 added the
  `accepts` verb (a proposed policy that refreshes or adopts `accept` lines) to all four engines, but the dispatcher's verb lists
  (route table, capability table, config-policy hook, per-verb help, ALL ACTIONS, typo suggestions, `.candor/run`, the three shell
  completions) did not know it, so `candor accepts` was "unknown action". `accept` (a policy LINE kind, one letter short) now exits 2
  naming the verb instead of being treated as a typo or a scan target.

- **Claude Code hook: policy violations that pre-date the edit no longer block every turn.** A field report (the field case,
  no edit made) got `block` with "an edit reached a forbidden effect" and 210 `[AS-EFF-006]` lines: the scan's policy gate is
  whole-tree, the baseline filtered only the effect diff, and a failing gate never stamps, so every first stop of every turn
  blocked. Both review scripts now run the same policy over the BASELINE report (`gate --report`, the engine's no-scan gate;
  `candor-query gate` for candor-scan) and block only on `[AS-EFF-nnn]` lines absent from it; the rest are a count
  ("N pre-existing ... not re-listed") and the clean pass stamps. A line is keyed whole (rule + fn + effect set + clause), so a
  second Fs call site inside a function that already violated is masked (as the diff side already masks it). No baseline, or a
  baseline gate that cannot be evaluated, fails closed: everything lists and the header no longer claims an edit did it.
  `candor gate` / CI unchanged. Tested on candor-java, candor-scan and candor-swift plus a mock-engine suite.
- **Claude Code hook, java: `candor hook-run` builds, finds the classes, and no longer loses stdin.** The generated
  command was hard-wired to `mvn -q compile 1>&2 && … CANDOR_CLASSES=target/classes`: Maven-only, one classes dir, and
  the build ran BEFORE the hook so a build that reads stdin drained the Stop-hook JSON (measured: `stop_hook_active`
  was ignored and the review re-ran). Now the generated command is `CANDOR_LANG=java … candor hook-run`; hook-run reads
  stdin first, builds with stdin from `/dev/null` (`./gradlew -q classes`, else `gradle`, `./mvnw`, `mvn compile`;
  override `CANDOR_BUILD`), discovers every module's `target/classes` and `build/classes/*/main` (Kotlin/Scala/Groovy
  included, tests excluded) and scans them as one. A failed build or no classes allows the turn with a notice that says
  candor did NOT check. Existing wirings (`CANDOR_CLASSES` set) keep working and are not built twice; installed hooks
  keep their old `mvn` prefix until `candor hook uninstall && candor hook install`. rust/ts/swift hooks unchanged.
- **Claude Code hook (java review): an empty diff is no longer "no new effects ✓".** `candor-review.sh` handed
  `candor-java diff` an extensionless temp path, which the engine reads as a report locator; the diff printed nothing and
  the review reported a clean verdict. The report path now ends `.json`, and a diff that returns no `changes` document
  is a setup error (exit 2).

- **Corpus A/B tooling: `bin/ab-price.py` and `bin/pubarm_cache.py`.** One pricing tool for an A/B (direction first, gate
  flips, the removed-row partition with a seeded C1/C2/C3), and a keyed cache of the PUBLISHED engine's arm so a lane does
  not rescan it; `corpus-ab.py --pre-cache/--post-cache VERSION:ENGINE` serves an arm from it (a miss is exit 3, never an
  empty arm). The cache root now travels with each job: on Linux python >= 3.14 pool workers fork from a forkserver that
  did not see a later `CANDOR_PUBARM`, and every cached arm missed.
- **MCP install docs list seventeen tools**, adding `candor_accepts` (candor-ts).
- **Release tooling follows candor-ts's moved spec declaration.** candor-ts now declares `SPEC_VERSION` in `spec-version.mjs`
  (shared by `query.mjs` and `gate-core.mjs`); `spec-bump.sh`, `release-preflight.sh` [1] and `release-test.sh`'s fixture tree
  read it there. Before, the bump skipped it and preflight [1] would have read no ts-query declaration.
- **`ENGINE_PIN` and the umbrella version move to 0.41.0**, so `candor update` and the Homebrew formula fetch this cut; the
  `adopt/` workflows (candor-java, candor-agents) and the VS Code / JetBrains clients (candor-ts, candor-java) pin 0.41.0.

## 2026-10-31 — the 0.40.18 family patch: call-target round 2 (released 2026-10-31 as 0.40.18)

- **Pins move to the 0.40.18 family line.** `bin/candor` `ENGINE_PIN` 0.40.17 → 0.40.18 (the four per-engine overrides stay empty); `adopt/candor.yml` `CANDOR_JAVA_VERSION`, `adopt/candor-digest.yml` `candor-agents@v0.40.18`, the VS Code extension's `candorTsVersion` and the JetBrains plugin's `candorJavaVersion`/`candorTsVersion` follow.

- **0.40.18 family patch.** No change to the umbrella's own surface. `ENGINE_PIN` moves to 0.40.18 once the
  engines are published, so `candor update` and the Homebrew formula fetch call-target round 2: candor-rust's std
  bound table generated from rust-src (R1444, R1430 in part); candor-java's JDK site table derived from pinned JDK
  bytecode and the S6 stream-decorator floor (R1441, R1452); candor-swift's transitive obligation-3 join and derived
  witness-site table (R1446); candor-ts's executed ECMA-262 site table, R1434/R1435 and the J3 CommonJS fix (R1450).
  SPEC text unchanged; candor-spec's proposal §1.3 records Tom's 2026-10-31 ruling on the site-clause fallback
  (option A declined; option B's class list fixed, as the backstop where resolution fails).

## 2026-10-25 — the 0.40.17 family patch: call-target round 1 (released 2026-10-25 as 0.40.17)

- **Pins move to the 0.40.17 family line.** `bin/candor` `ENGINE_PIN` 0.40.16 → 0.40.17 (the four per-engine overrides stay empty); `adopt/candor.yml` `CANDOR_JAVA_VERSION`, `adopt/candor-digest.yml` `candor-agents@v0.40.17`, the VS Code extension's `candorTsVersion` and the JetBrains plugin's `candorJavaVersion`/`candorTsVersion` follow.

- **0.40.17 family patch.** No change to the umbrella's own surface. `ENGINE_PIN` moves to 0.40.17, so
  `candor update` and the Homebrew formula fetch the engines this cut published: the first round of the
  call-target restructure (candor-java one `CallTargets` entry point for dependency-typed receivers;
  candor-swift one dependency-hook lookup and keys for `open` class members; candor-ts one target oracle for the
  implicit readers; candor-rust path-value typing, R400 and R1429), plus conformance PART 104.
- **`BACKLOG.md` is the plan again.** The July–October backlog moved unchanged to
  `history/BACKLOG-2026-07-to-09.md`; the new `BACKLOG.md` leads with the call-target program. `bin/release-preflight.sh`
  excludes `BACKLOG*.md` from its stale-spec-string scans and conformance-skip licence.

## 2026-10-24 — the 0.40.16 family patch (released 2026-10-24 as 0.40.16)

- **Pins move to the 0.40.16 family line.** `bin/candor` `ENGINE_PIN` 0.40.15 → 0.40.16 (the four per-engine overrides stay empty); `adopt/candor.yml` `CANDOR_JAVA_VERSION`, `adopt/candor-digest.yml` `candor-agents@v0.40.16`, the VS Code extension's `candorTsVersion` and the JetBrains plugin's `candorJavaVersion`/`candorTsVersion` follow.
- **0.40.16 family patch.** No change to the umbrella's own surface. `ENGINE_PIN` moves to 0.40.16, so `candor update`
  and the Homebrew formula fetch the engines this cut published (SPEC ⟨0.40⟩ union clarifications, PARTs 101–103;
  candor-java R1336/R1360/R1371/R1378 and the paired-sidecar fallback; candor-swift R1357/R1368/R1375/R1376;
  candor-rust R1324 with the rule-3 escape guard, R1345/R1349/R1351–R1353/R1367).

## 2026-10-22 — the 0.40.15 family patch (released 2026-10-22 as 0.40.15)

- **Pins move to the 0.40.15 family line.** `bin/candor` `ENGINE_PIN` 0.40.14 → 0.40.15 (the four per-engine overrides stay empty); `adopt/candor.yml` `CANDOR_JAVA_VERSION`, `adopt/candor-digest.yml` `candor-agents@v0.40.15`, the VS Code extension's `candorTsVersion` and the JetBrains plugin's `candorJavaVersion`/`candorTsVersion` follow.
- **0.40.15 family patch.** No change to the umbrella's own surface. `ENGINE_PIN` moves to 0.40.15, so `candor update`
  and the Homebrew formula fetch the engines this cut published (candor-java R1235/R1239 chain + R1337; candor-rust
  R1265/R1319 residue, R1347, R1324 partial).

## 2026-10-21 — corpus-ab memory tracks --jobs, not corpus size (R1228) (released 2026-10-21 as 0.40.14)

- **0.40.14 family patch.** `ENGINE_PIN` moves to 0.40.14, so `candor update` and the Homebrew formula fetch the engines
  this cut published (all four engines strip a UTF-8 byte-order mark at byte 0, R1224; candor-java R1232/R1263).
- **Pins move to the 0.40.14 family line.** `bin/candor` `ENGINE_PIN` 0.40.13 → 0.40.14 (the four per-engine overrides stay empty); `adopt/candor.yml` `CANDOR_JAVA_VERSION`, `adopt/candor-digest.yml` `candor-agents@v0.40.14`, the VS Code extension's `candorTsVersion` and the JetBrains plugin's `candorJavaVersion`/`candorTsVersion` follow.

- **`bin/corpus-ab.py` no longer holds the corpus in memory (SOUNDNESS R1228).** The main process kept every
  entry's parsed PRE and POST rows until the run ended, so its peak grew with corpus size whatever `--jobs`
  was; in the 2026-10-19 OOM three corpus-ab main processes held 12.7, 9.6 and 5.9 GB while their workers
  held 0.02 GB each. Each worker now reduces its entry to counts and diff records before returning, which is
  exact because the corpus entry is in every key. Over 336 Java report entries (578 MB) at `--jobs 2`, main
  peak RSS fell from 3,063 MB to 102 MB. Every count, partition, bucket and table row is unchanged, checked
  byte for byte on five corpora and two pair-mode runs. One output change: `--out`'s detail records, and the six-row samples printed
  under `--buckets`/`--losses`, are now in key order. They used to follow Python's per-process hash seed, so
  two runs over the same reports wrote different bytes. Giving the same entry twice is now a usage error
  (exit 2); before, both scans were merged into one key space and the row and key counts disagreed.

## 2026-10-18 — the Claude Code hook no longer blocks a turn on a code named in prose (candor#1) (released 2026-10-19 as 0.40.13)

- **0.40.13 family patch.** `ENGINE_PIN` moves to 0.40.13, so `candor update` and the Homebrew formula fetch the engines
  this cut published (candor-rust R1202/R1206–R1209/R1213–R1215, candor-java R1201/R1203–R1205/R1217).
- **Pins move to the 0.40.13 family line.** `bin/candor` `ENGINE_PIN` 0.40.12 → 0.40.13 (the four per-engine overrides stay empty); `adopt/candor.yml` `CANDOR_JAVA_VERSION`, `adopt/candor-digest.yml` `candor-agents@v0.40.13`, the VS Code extension's `candorTsVersion` and the JetBrains plugin's `candorJavaVersion`/`candorTsVersion` follow.

- **`candor-review.sh` / `candor-review-source.sh` read a cannot-evaluate exit as a policy violation.** The
  review told a real violation from a setup error by grepping the scan log for bare `AS-EFF`. The JVM
  baseline-provenance refusal exits 2 and says, in prose, *"never a bogus AS-EFF-005 wave"*, so the grep
  matched the sentence, the review returned 1, and the Stop hook BLOCKED every turn — including turns with
  no repo edits — under the header `ARCHITECTURE GATE FAILED`. Every engine renders a finding as
  `[AS-EFF-NNN] …` (java `render()`, rust `gate.rs`, ts `scan.mjs`/`query.mjs`, swift `main.swift`/
  `GateReportCLI.swift`), so the review scripts, `stop-hook.sh`'s notice and `lib-candor-summary.sh`'s
  code list now match only the bracketed form. A real violation still blocks: the existing `[AS-EFF-006]`
  tests pass unchanged, and three new tests in `test-stop-hook.sh` (exit 2 with that prose, both review
  forms) fail on the previous scripts and pass now.

## 2026-10-16 — the 0.40.12 family patch (released 2026-10-16 as 0.40.12)

- **Pins move to the 0.40.12 family line.** `bin/candor` `ENGINE_PIN` 0.40.11 → 0.40.12 (the four per-engine overrides stay empty); `adopt/candor.yml` `CANDOR_JAVA_VERSION`, `adopt/candor-digest.yml` `candor-agents@v0.40.12`, the VS Code extension's `candorTsVersion` and the JetBrains plugin's `candorJavaVersion`/`candorTsVersion` follow.
- **`UMBRELLA_VERSION` moves to 0.40.12** with the family. A within-spec patch (spec stays 0.40): `SPEC.md` and
  `conformance/` are unchanged since the 0.40.11 cut, and the highest rung marker is still ⟨0.40⟩. Gate verdicts
  move on real code in two engines:
  - **candor-rust** (candor-scan) gives a hand-written operator impl its call edge back where a macro-made impl of
    the same operator sat beside it (R1180): bigdecimal's arithmetic and similar operator code lose an `ambiguous:`
    `Unknown` they carried since 0.40.8, so `deny Unknown` now passes over 376 corpus rows where 0.40.11 failed. A
    macro-made compound-assignment impl gets a unit (R1182: `deny Unknown` fails over 1,606 new rows in rend,
    x11rb-protocol, bitflags and others), and a value handed to a chained dependency's conversion or bit-operator
    body is disclosed (R1181, R1186, R1196, R1197: 647 chained rows, tokio, reqwest, hyper, quinn-proto among them).
    No concrete-effect gate moves over its corpus in either direction.
  - **candor-java** charges a comparator where a sort or an ordered container runs it, and reaches the elements'
    `compareTo` in more shapes (R1184, R1188, R1189, R1195, R1198): `deny <E>` now fails over 159 corpus rows,
    among them groovy's `toSorted`, JDA's `MemberImpl.getRoles`, jgit's `DescribeCommand.getBestMatch` and
    liquibase's SQL generators. Its generated framework table discloses 31,667 framework members as `Unknown`
    (R1193), so `deny Unknown` fails over 4,912 rows, mostly code calling jackson, Spring and JNA without scanning
    them. Nothing passes where 0.40.11 failed.

  Each engine's CHANGELOG lists the gates and the counts. candor-spec carries the register only. candor-swift,
  candor-ts and candor-agents are version-only cuts. `adopt/`, `integrations/` and `fingerprint/` are as they were.
  `ENGINE_PIN` moves to 0.40.12 after the engines are published, so `candor update` and the Homebrew formula fetch
  them.

## 2026-10-15 — the 0.40.11 family patch (released 2026-10-15 as 0.40.11)

- **Pins move to the 0.40.11 family line.** `bin/candor` `ENGINE_PIN` 0.40.10 → 0.40.11 (the four per-engine overrides stay empty); `adopt/candor.yml` `CANDOR_JAVA_VERSION`, `adopt/candor-digest.yml` `candor-agents@v0.40.11`, the VS Code extension's `candorTsVersion` and the JetBrains plugin's `candorJavaVersion`/`candorTsVersion` follow.
- **`UMBRELLA_VERSION` moves to 0.40.11** with the family. A within-spec patch (spec stays 0.40): `SPEC.md` and
  `conformance/` are unchanged since the 0.40.10 cut, and the highest rung marker is still ⟨0.40⟩. Gate verdicts
  move on real code in three engines:
  - **candor-rust** closes silent under-reports in candor-scan: a compound assignment (`a += b`) over an effectful
    `AddAssign`-family impl (R1177), and a trait default inherited by one of two same-named implementors (R1171). No
    concrete-effect gate moves over its corpus; `deny Unknown` now fails over fixedbitset's set operations, bitvec's
    bit operators, num-bigint's `mul_assign` and similar operator code whose impls were already `Unknown`.
  - **candor-java** charges the elements' `compareTo` when a collection of project values is sorted or ordered
    (R1179): `deny Log` now fails over kafka-streams' task registries, `deny Fs` over lucene-core's `Query.visit`
    implementations and unboundid's `RDN.getNameValuePairs`. A collection handed to a chained dependency is disclosed
    `Unknown` (R1174). Nothing passes where 0.40.10 failed.
  - **candor-swift**'s report is now the same on every run: a 0.40.10 report could differ between identical runs on
    some projects (wikipedia-ios and iina measured), so a gate could change verdict with no code change (R1175). Its
    comparison-witness walk is complete and reaches five more in-package shapes (R1175, R1176, R1185); `deny
    Unknown` now fails over periphery's `SourceGraph`, Carthage's `DependencyGraph` and swift-package-manager's
    `Environment` among others, and no concrete-effect gate moved over its corpus.

  Each engine's CHANGELOG lists the gates and the counts. candor-spec carries the register only. candor-ts and
  candor-agents are version-only cuts. `adopt/`, `integrations/` and `fingerprint/` are as they were. `ENGINE_PIN`
  moves to 0.40.11 after the engines are published, so `candor update` and the Homebrew formula fetch them.

## 2026-10-14 — the 0.40.10 family patch (released 2026-10-14 as 0.40.10)

- **Pins move to the 0.40.10 family line.** `bin/candor` `ENGINE_PIN` 0.40.9 → 0.40.10 (the four per-engine overrides stay empty); `adopt/candor.yml` `CANDOR_JAVA_VERSION`, `adopt/candor-digest.yml` `candor-agents@v0.40.10`, the VS Code extension's `candorTsVersion` and the JetBrains plugin's `candorJavaVersion`/`candorTsVersion` follow.
- **`UMBRELLA_VERSION` moves to 0.40.10** with the family. A within-spec patch (spec stays 0.40): `SPEC.md` and
  `conformance/` are unchanged since the 0.40.9 cut, and the highest rung marker is still ⟨0.40⟩. Gate verdicts
  move on real code in three engines:
  - **candor-rust** closes silent under-reports in candor-scan (a dependency's operator impl on a primitive,
    in-crate generics that run their argument's std-trait impl, `.await` on a crate-local future, `impl Tr for
    dep::X` beside a local `X`; R1164, R1167–R1169), discloses a local std-trait impl handed to a chained
    dependency (R1165), and charges drops inside std and generic bodies in the deep engine (R1117). Gates only
    tighten: `deny Clock` now fails over mysql_async's connection and query paths, `deny Log` over tokio's
    `process::Command::status`/`Child::kill`/`wait`, `deny Rand` over hickory-net's UDP client, `deny Net` over
    mysql_async's `Endpoint::check`, and chained `deny Clock` over aws-smithy-runtime's orchestrator. No effect and
    no `Unknown` is lost anywhere in its corpus.
  - **candor-java** models the JDK's collection operations for `equals`/`hashCode` re-entry and charges a caller
    the override it hands to a generic method (R1166). The false `List.add` charge is removed, so gates move both
    ways: `deny Fs` now passes over ant's `Concat.add` and zookeeper's `MultiOperationRecord.add`, `deny Log` over
    protobuf-java's `Api$Builder.addMethods(Method)`, and `deny Llm` over spring-ai-model's
    `DefaultToolCallingManager.buildConversationHistoryAfterToolExecution`; `deny Net` now fails over jedis's
    `Pipeline.close` and `deny Fs` over kafka-clients' `AbstractFetch.closeInternal`. Across a chain the new
    case is disclosed `Unknown`, not charged. Its κ hedge table is regenerated.
  - **candor-swift** discloses a user `Equatable`/`Comparable`/`Hashable` witness handed to a chained package
    (R974 (a)); `deny Fs Unknown` moves on such a call, and no gate moved over its chained corpus.

  Each engine's CHANGELOG lists the gates and the counts. candor-spec carries the register only. candor-ts and
  candor-agents are version-only cuts. `bin/corpus-ab.py` (a maintainer tool, not shipped behaviour) now counts a
  lost list element rather than a changed list value, and reports a lost effect or a dropped `Unknown` even when
  the row also gained something. `adopt/`, `integrations/` and `fingerprint/` are as they were. `ENGINE_PIN` moves
  to 0.40.10 after the engines are published, so `candor update` and the Homebrew formula fetch them.

## 2026-10-13 — the 0.40.9 family patch (released 2026-10-13 as 0.40.9)

- **Pins move to the 0.40.9 family line.** `bin/candor` `ENGINE_PIN` 0.40.8 → 0.40.9 (the four per-engine overrides stay empty); `adopt/candor.yml` `CANDOR_JAVA_VERSION`, `adopt/candor-digest.yml` `candor-agents@v0.40.9`, the VS Code extension's `candorTsVersion` and the JetBrains plugin's `candorJavaVersion`/`candorTsVersion` follow.
- **`UMBRELLA_VERSION` moves to 0.40.9** with the family. A within-spec patch (spec stays 0.40): `SPEC.md` and
  `conformance/` are unchanged since the 0.40.8 cut, and the highest rung marker is still ⟨0.40⟩. candor-rust
  carries scan-only fixes that close silent under-reports: operators reached through a cast, a
  reference-to-primitive impl or a macro-made impl, glob-imported types, a bin calling its own library,
  `macro_rules!` names defined twice and `pub` trait default bodies (R1150–R1157, R1159–R1162). Gate verdicts
  move on real code: `deny Fs` now fails over tokio's `Child*::into_owned_fd`, bindgen's `Module::parse` and
  dunce's `realpath`; `deny Log` over regex-automata's `dfa::search::init_fwd`/`init_rev`; `deny Env` over
  azure_identity's credential constructors; `deny Rand` over rand_core 0.9's `BlockRng::from_rng`. `deny Rand`
  now passes over rand_core's `getrandom` error methods and over rand_core 0.5/0.6's `read`, where
  `deny Rand Unknown` still fails. candor-rust's CHANGELOG lists the gates and the counts. candor-spec carries
  the register only. candor-java, candor-ts, candor-swift and candor-agents are version-only cuts. `adopt/`,
  `integrations/` and `fingerprint/` are as they were. `ENGINE_PIN` moves to 0.40.9 after the engines are
  published, so `candor update` and the Homebrew formula fetch them.

## 2026-10-13 — the 0.40.8 family patch (released 2026-10-13 as 0.40.8)

- **Pins move to the 0.40.8 family line.** `bin/candor` `ENGINE_PIN` 0.40.7 → 0.40.8 (the four per-engine overrides stay empty); `adopt/candor.yml` `CANDOR_JAVA_VERSION`, `adopt/candor-digest.yml` `candor-agents@v0.40.8`, the VS Code extension's `candorTsVersion` and the JetBrains plugin's `candorJavaVersion`/`candorTsVersion` follow.
- **`UMBRELLA_VERSION` moves to 0.40.8** with the family. A within-spec patch (spec stays 0.40): `SPEC.md` and
  `conformance/` are unchanged since the 0.40.7 cut, and the highest rung marker is still ⟨0.40⟩. candor-rust
  carries scan-only fixes that close silent under-reports: operators on reference, renamed-trait, macro-made
  and derived impls, nested-fn and glob-typed parameters, generic callers, and calls inside a local
  `macro_rules!` (R1130, R1131, R1136, R1137, R1139–R1146, R1149). Gate verdicts move on real code: `deny Log`
  now fails over mio's `register` family, memchr's `memchr_raw` family, h2, hyper's chunked decoder, redis and
  jni 0.22's `Env`; `deny Net` over mio's socket functions; `deny Fs` over cc's `Build::which` and grep-cli's
  `resolve_binary`; `deny Unknown` now passes over glob's `glob`, clap's `_propagate_subcommand` and http's
  `HeaderValue::partial_cmp`. No concrete effect is lost anywhere in the corpus. candor-rust's CHANGELOG lists
  the gates and the renamed operator units. candor-spec carries the register only. candor-java, candor-ts,
  candor-swift and candor-agents are version-only cuts. `adopt/`, `integrations/` and `fingerprint/` are as they
  were. `ENGINE_PIN` moves to 0.40.8 after the engines are published, so `candor update` and the Homebrew
  formula fetch them.

## 2026-10-12 — the 0.40.7 family patch (released 2026-10-12 as 0.40.7)

- **Pins move to the 0.40.7 family line.** `bin/candor` `ENGINE_PIN` 0.40.6 → 0.40.7 (the four per-engine overrides stay empty); `adopt/candor.yml` `CANDOR_JAVA_VERSION`, `adopt/candor-digest.yml` `candor-agents@v0.40.7`, the VS Code extension's `candorTsVersion` and the JetBrains plugin's `candorJavaVersion`/`candorTsVersion` follow.
- **`UMBRELLA_VERSION` moves to 0.40.7** with the family. A within-spec patch (spec stays 0.40): `SPEC.md` is
  unchanged since the 0.40.6 cut, and the highest rung marker is still ⟨0.40⟩. candor-rust carries scan-only
  drop-glue and comparison fixes (R198, R200/R1121, R201, R209, R323, R1111, R1122–R1124, R1129, R1134 and R1128's
  derive route close silent under-reports; R1120, R1125 and R1127's async-block half remove over-charges) and a
  new CI gate, `soundness/run_handoff.sh`. Gate verdicts move on real code: `deny Log` now fails over jni 0.21's
  `JNIEnv`/`JList` wrappers and tokio's `Runtime::block_on`/`LocalSet::block_on`, `deny Rand` over mongodb's
  `SessionRawBatchCursor::generic_new`, and `deny Log` now passes over tokio's runtime driver `park` family —
  candor-rust's CHANGELOG lists them. candor-spec carries the register only. candor-java, candor-ts,
  candor-swift and candor-agents are version-only cuts. `adopt/`, `integrations/` and `fingerprint/` are as they
  were. `ENGINE_PIN` moves to 0.40.7 after the engines are published, so `candor update` and the Homebrew
  formula fetch them.

## 2026-10-11 — the 0.40.6 family patch (released 2026-10-11 as 0.40.6)

- **Pins move to the 0.40.6 family line.** `bin/candor` `ENGINE_PIN` 0.40.5 → 0.40.6 (the four per-engine overrides stay empty); `adopt/candor.yml` `CANDOR_JAVA_VERSION`, `adopt/candor-digest.yml` `candor-agents@v0.40.6`, the VS Code extension's `candorTsVersion` and the JetBrains plugin's `candorJavaVersion`/`candorTsVersion` follow.
- **`UMBRELLA_VERSION` moves to 0.40.6** with the family. A within-spec patch (spec stays 0.40). `SPEC.md`
  changed since the 0.40.5 cut, as clarification only, under the existing ⟨0.40⟩ marker: §3.1 records the
  owner's 2026-10-11 ruling that a class filter is answered as written (`deny Net[<all three>]` over an entry
  with no `netClass` is refused; `Net[*]` / bare `Net` is answered, and likewise for `Unknown[…]`), §6.2's
  filter bullets point at it, and a present-and-empty `netClass` is read as absent. All four engines already
  behaved this way, conformance PART 97 (arms B3, D2) pins it, and no engine verdict moves.
  candor-rust carries R1098 (a comparison over a std wrapper reaches the element's `PartialEq`/`PartialOrd`)
  and five drop-glue silences closed per row (R297/R195, R300, R829, R1116, R1118) — gate verdicts can go
  red where a destructor really runs, e.g. tempfile's `NamedTempFile::into_file` now fails `deny Fs`.
  candor-swift carries R1109 (a conformer through a refining protocol is an implementor). candor-spec carries
  the Lean checker's Phase 2 first slice (the `Net` destination class) and PART 97 arm D. candor-java,
  candor-ts and candor-agents are version-only cuts. `adopt/`, `integrations/` and `fingerprint/` are as they
  were. `ENGINE_PIN` moves to 0.40.6 after the engines are published, so `candor update` and the Homebrew
  formula fetch them.

## 2026-10-11 — the 0.40.5 family patch (released 2026-10-11 as 0.40.5)

- **Pins move to the 0.40.5 family line.** `bin/candor` `ENGINE_PIN` 0.40.4 → 0.40.5 (the four per-engine overrides stay empty); `adopt/candor.yml` `CANDOR_JAVA_VERSION`, `adopt/candor-digest.yml` `candor-agents@v0.40.5`, the VS Code extension's `candorTsVersion` and the JetBrains plugin's `candorJavaVersion`/`candorTsVersion` follow.
- **`UMBRELLA_VERSION` moves to 0.40.5** with the family. A within-spec patch (spec stays 0.40). `SPEC.md`
  changed since the 0.40.4 cut, as clarification only: §6.2 `only` gains rule 4 (a listed permitted scope
  matches by exact segment run, and the implicit `A -> A` is the set `from` binds, SOUNDNESS R1103) and the
  Scope-matching paragraph names the trailing-separator anchor `app::` / `app.` (R681). All four engines
  already behaved this way, conformance PART 49b and PART 64 pin it, and no engine verdict moves.
  candor-java carries R1097 (a framework member overridden in another surveyed jar now discloses, or resolves
  when that jar is chained). candor-swift carries R1101–R1106 and the three silences its independent audit
  found and fixed (R1099, R1100, R1107). candor-spec carries the Lean checker's Phase 1, PART 49b/15e and the
  register. candor-rust, candor-ts and candor-agents are version-only cuts. `adopt/`, `integrations/` and
  `fingerprint/` are as they were. `ENGINE_PIN` moves to 0.40.5 after the engines are published, so
  `candor update` and the Homebrew formula fetch them.

## 2026-10-10 — the 0.40.4 family patch (released 2026-10-10 as 0.40.4)

- **Pins move to the 0.40.4 family line.** `bin/candor` `ENGINE_PIN` 0.40.3 → 0.40.4 (the four per-engine overrides stay empty); `adopt/candor.yml` `CANDOR_JAVA_VERSION`, `adopt/candor-digest.yml` `candor-agents@v0.40.4`, the VS Code extension's `candorTsVersion` and the JetBrains plugin's `candorJavaVersion`/`candorTsVersion` follow.
- **`UMBRELLA_VERSION` moves to 0.40.4** with the family. A within-spec patch (spec stays 0.40; `SPEC.md` is
  unchanged since the 0.40.3 cut): candor-rust, candor-ts and candor-swift carry the v045 soundness wave
  (candor-swift's R1086 closes a silence v0.40.3 introduced), candor-java's derived JDK indexes are now pinned
  inputs rather than a property of the JDK that built the jar (R1094: the v0.40.3 jar was built on JDK 17 and
  missed 23 callback disclosures), candor-spec carries the register, PART 97/98 and `MODEL-DEFINITIONS.md`, and
  candor-agents is a version-only cut. `adopt/`, `integrations/` and `fingerprint/` are as they were.
  `ENGINE_PIN` moves to 0.40.4 after the engines are published, so `candor update` and the Homebrew formula
  fetch them.
- **README: the conformance suite is "automated", not "machine-checked".** "Machine-checked" claimed proof the
  suite does not give. The conformance suite is a differential test;
  candor-spec's `lean/` model is machine-checked, and LEAN-CHECKER-PLAN.md §4 lists "machine-checked" as
  wording to avoid for anything that is tested rather than proved. Now "an automated four-way conformance
  suite".
- **`corpus-ab.py` no longer calls an unproven arm difference "legitimate".** When both arms hash to the same
  file and differ only in arguments, the arm-identity line now says the engines were NOT proven to differ. A wrapper script (`bash arm.sh pre|post`) hashes identically while
  choosing different engines by its argument; a java lane's real A/B printed one hash for both arms and the
  old wording read it as a sanctioned one-binary differential.

## 2026-10-09 — the 0.40.3 family patch (released 2026-10-09 as 0.40.3)

- **Pins move to the 0.40.3 family line.** `bin/candor` `ENGINE_PIN` 0.40.2 → 0.40.3 (the four per-engine overrides stay empty); `adopt/candor.yml` `CANDOR_JAVA_VERSION`, `adopt/candor-digest.yml` `candor-agents@v0.40.3`, the VS Code extension's `candorTsVersion` and the JetBrains plugin's `candorJavaVersion`/`candorTsVersion` follow.
- **`UMBRELLA_VERSION` moves to 0.40.3** with the family. A within-spec patch (spec stays 0.40; `SPEC.md` is
  unchanged since the 0.40.2 cut): candor-rust, candor-java (the framework table's JDK package list is now a
  pinned input, closing R1082, and R1077's loader disclosure — see its changelog for the user-visible cost),
  candor-ts and candor-swift carry the v044 soundness wave, candor-spec the register, and candor-agents is a
  version-only cut. `adopt/`, `integrations/` and `fingerprint/` are as they were. `ENGINE_PIN` moves to 0.40.3
  after the engines are published, so `candor update` and the Homebrew formula fetch them.
- **`candor-ts/package-lock.json`'s root `version` is now a staged site.** Since candor-ts R1062 the lockfile
  ships as the npm shrinkwrap, so a cut that left it behind would publish a shrinkwrap naming the previous
  version; the 0.40.2 cut moved it by hand. The bump anchors on the `"name": "candor-ts",` line, so only the
  top-level and `packages[""]` entries move — `release-test.sh` asserts both, and that a pinned
  dependency's `version` does not.

## 2026-10-09 — the 0.40.2 family patch (released 2026-10-09 as 0.40.2)

- **Pins move to the 0.40.2 family line.** `bin/candor` `ENGINE_PIN` 0.40.1 → 0.40.2 (the four per-engine overrides stay empty); `adopt/candor.yml` `CANDOR_JAVA_VERSION`, `adopt/candor-digest.yml` `candor-agents@v0.40.2`, the VS Code extension's `candorTsVersion` and the JetBrains plugin's `candorJavaVersion`/`candorTsVersion` follow.
- **`UMBRELLA_VERSION` moves to 0.40.2** with the family. A within-spec patch (spec stays 0.40; `SPEC.md` is
  unchanged since the 0.40.1 cut): candor-rust, candor-java (the generated framework member→effect table,
  R492/R727 — see its changelog for the user-visible cost), candor-ts and candor-swift carry the v043
  soundness wave, candor-spec the register, and candor-agents is a version-only cut. No change to the
  umbrella's own surface — `adopt/`, `integrations/`, `fingerprint/` are as they were. `ENGINE_PIN` moves
  to 0.40.2 after the engines are published, so `candor update` and the Homebrew formula fetch them.

## 2026-10-08 — the 0.40.1 family patch: the VS Code extension tracks its server pin again (released 2026-10-08 as 0.40.1)

- **Pins move to the 0.40.1 family line.** `bin/candor` `ENGINE_PIN` 0.40.0 → 0.40.1 (the four per-engine overrides stay empty); `adopt/candor.yml` `CANDOR_JAVA_VERSION`, `adopt/candor-digest.yml` `candor-agents@v0.40.1`, the VS Code extension's `candorTsVersion` and the JetBrains plugin's `candorJavaVersion`/`candorTsVersion` follow.
- **The VS Code extension's own `version` moves 0.39.2 → 0.40.1.** The 0.40.0 pin commit (`9945a4b`) moved
  `candorTsVersion` to 0.40.0 and left the extension at 0.39.2, so `test-vscode.sh` gate 4 (the extension's
  major.minor must track the server pin's) turned the umbrella's `vscode extension` workflow red on `main`:
  `drift: extension 0.39.2 does not track the server pin 0.40.0 (major.minor)`. Locally after the edit:
  `test-vscode: 15 passed, 0 failed`. The same trap as the ⟨0.36⟩ cut — the version is a different axis
  from the pin, and the gate couples them deliberately.
- **`UMBRELLA_VERSION` moves to 0.40.1** with the family. A within-spec patch (spec stays 0.40): every engine,
  candor-spec and candor-agents carry post-0.40.0 soundness fixes, so this is a family cut and `ENGINE_PIN`
  moves to 0.40.1 after the engines are published, so `candor update` and the Homebrew formula fetch them.
- `CLAUDE.md` records the release procedure that does not re-run gates over unchanged engine source, and the
  truth-monotone bar against the last release (`135bfa6`; docs only).

## 2026-10-07 — the ⟨0.40⟩ family cut: adopt describes the new-function baseline rule (released 2026-10-07 as 0.40.0)

- **Pins move to the 0.40.0 family line.** `ENGINE_PIN` 0.39.2 → 0.40.0, and the four per-engine overrides
  the 0.39.3 cut left live (`ENGINE_PIN_{JAVA,TS,RUST,SWIFT}=0.39.3`) are CLEARED — 0.40.0 is a full family
  cut, candor-agents included. adopt (`CANDOR_JAVA_VERSION`, `candor-agents@v0.40.0`), VS Code and JetBrains
  pins follow. `bin/pin-currency.sh`: 0 stale.
- **The drop-in adoption docs describe ⟨0.40⟩'s baseline rule** (`0d3907d`). `adopt/candor.yml` and
  `adopt/README.md` say that a function ABSENT from the baseline that performs an effect now fails the gate
  (AS-EFF-005, exit 1), and give the remedy: review `candor diff <this run's report> <baseline>` (current
  first), then re-record the baseline in the same PR. `adopt/candor-init.sh` now copies the report's
  `.callgraph.json` beside the baseline, as `candor init` already did — under ⟨0.40⟩ the sidecar no longer
  decides whether AS-EFF-005 fires, only whether a firing is labelled `origin:"new"` or `"existing"`.
- **`UMBRELLA_VERSION` moves to 0.40.0** with the family. This is a FAMILY cut — all four engines,
  candor-spec and candor-agents — so the front door returns to one line: `ENGINE_PIN` moves to 0.40.0 and the
  four per-engine pins 0.39.3 left set (`ENGINE_PIN_{JAVA,TS,RUST,SWIFT}`) are cleared, after the engines
  are published.
- **Also in this release**, and recorded in the two dated sections below: the adopt stub's `diff` example
  now puts NEW first (2026-10-06), the corpus known-findings ledger is empty and calibrated on a fixture
  (2026-10-06), and `release-verify.sh`'s family form honours every per-engine pin ahead of the line
  (2026-09-30).

## 2026-10-06 — the adopt stub's `diff` example had its arguments backwards (released 2026-10-07 as 0.40.0)

- **`candor init`'s generated usage text said `diff old.json new.json`; every engine's `diff` is
  `<current> <baseline>` — NEW first** (SPEC §3.3.1). A consumer following it (a field case) saw an added `Rand`
  printed as `{ -Rand }` and every new function as `(removed fn)`. The stub now prints
  `diff new.json old.json` and says NEW first. **Already-generated text in a consumer's repo is not
  rewritten** — `candor init` writes `.candor/README.md` only when it is absent. Swap the two arguments by
  hand, or delete that file and re-run `candor init`.
- **The corpus known-findings ledger is now EMPTY.** `corpus-ledger.test` went red when swift vein B closed
  R578 (an entry may only name an OPEN row), and the scheduled `corpus` run went red when R576 — closed by
  rust vein C, but still listed open because its last column led with `OPEN` (fixed in candor-spec) —
  stopped reproducing. Both entries are gone, so a recurrence of either reads as a FINDING. The calibration
  now runs its mechanics on a FIXTURE ledger, so an empty live ledger cannot make it test nothing; it was
  shown to fail with a closed row seeded back in.

## 2026-09-30 — release-verify honours every per-engine pin, not just rust's (released 2026-10-07 as 0.40.0)

- **`candor.test.sh`'s "java pin leaves swift on the family line" went red on the 0.39.3 pin bump**, for
  the reason its rust sibling did at 0.38.1: it asserted swift sits on `ENGINE_PIN`, true only while
  `ENGINE_PIN_SWIFT` is empty. It now asserts the invariant — swift resolves identically with and without a
  java pin, to swift's own pin. The pin commit and the release-verify commit were both pushed with this
  gate red: the pin bump ran no local umbrella gate, and the next commit chained its push onto a pipeline
  that did not stop on `fast-gates`' exit code.

- **`release-verify.sh`'s family form (what the weekly `release-audit` runs) went red the day 0.39.3 shipped,
  over a correct release.** 0.39.3 left candor-agents out, so the tooling treated it as SCOPED: `ENGINE_PIN`
  stayed 0.39.2 and all four engines were pinned AHEAD to 0.39.3. The rust crates check already excused a
  crate that matched its own pin; npm (`ENGINE_PIN_TS`), `adopt/candor.yml` and jbang's catalog
  (`ENGINE_PIN_JAVA`) compared against the family version and failed. Each now accepts its engine's pin
  when that pin is AHEAD of the family line, and nothing else — a version neither the family line nor the
  pin names still fails. Pinned by four `release-test.sh` rows whose fixture, for the first time, carries
  the adopt/ and jbang files; the main row fails on the previous script.

## 2026-09-29 — release-tooling fixes, census instruments, and the method rules (released 2026-09-30 as 0.39.3)

- **Pins moved to 0.39.3.** candor-agents had nothing to release, so the cut is SCOPED: `ENGINE_PIN` stays on
  the family line (0.39.2) and all four engines are pinned to 0.39.3 via `ENGINE_PIN_{JAVA,TS,RUST,SWIFT}` —
  **clear all four at the next family cut.** `adopt/candor.yml`, the vscode `candorTsVersion` and the
  jetbrains `candorTsVersion`/`candorJavaVersion` move to 0.39.3 with them.
- **Release notes over GitHub's body limit no longer lose entries silently.** `_release_notes.sh` cut an
  oversized section with `head -c` and appended only "Full notes: CHANGELOG.md" — on candor-rust's
  ⟨0.39.3⟩ section (131,698 bytes) that dropped six entries, four of them ⚠ gate-changing, from the release
  page. It now cuts at an entry boundary and lists the bold lead of every omitted entry, ⚠ first, and
  never splits a UTF-8 sequence. A section under the cap is still published byte-for-byte. A release-panel
  review of the first cut found three more ways to drop an entry unnamed — prose under an omitted heading,
  too many entries for the trailer (it fell straight to naming none), and `- ` lines inside a code fence
  read as entries — so the trailer now degrades in steps (full names, shortened names, ⚠ names plus a
  count, a count), headings are named, fences are respected, and one entry larger than the page is cut
  inside and still listed. Pinned by eight `release-test.sh` rows.
- **`release-preflight.sh` [7c] no longer stops a release over a deliberately quoted test line.** Its
  predicate moved to `bin/_shell_output_damage.sh`, which has a `--selftest` (now in `fast-gates.sh`) —
  it previously had no calibration at all. The XCTest alternative now requires real XCTest's timing
  tail (`(N unexpected) in X (Y) seconds`), which a shell splice always carries and a human quotation
  reliably drops; it also now matches XCTest's real tab indent, which it never did. Measured over 2,624
  commits in all seven repos: exactly one verdict changes — candor-swift `92496cb`, a §1b calibration
  quote that would otherwise have failed preflight at step 0 over pushed history.
- **`bin/fast-gates.sh`**: the `bin/**` warning no longer fires on an already-pushed change (it asks
  whether HEAD is ahead of `origin/<branch>`, falling back safely when no upstream exists); the verdict
  counts gates instead of printing a literal.
- **`bin/corpus-census-ts.tsv` + `bin/corpus-census.sh`**: the pinned TS roster records dependency state
  (column 8) and engine-measured foreign dispatch keys (column 9), because the foreign arm was
  unreachable with no dependencies installed (SOUNDNESS R767); the header warns that a near-zero foreign
  figure over an uninstalled entry is unmeasured, not safe.
- **`bin/policy-sweep.sh` + `bin/policy-sweep-check.py`** (R731), **`bin/assert-audit.sh`** (R158, R221,
  R293), **`bin/release-test.sh`** (283 assertions that could pass because their needle was found), and
  the **chained census arm** for rust (R673) — instrument work since 2026-09-25.
- **`CLAUDE.md`** gained the method rules measured this fortnight (brief the property, not the remedy or
  the number; the corpus A/B cannot find a silence; veins not rows; the three directions of the
  disclosure ruling), and `bin/AGENT-SWEEP-BRIEF.md` moved out of a session scratchpad.

## 2026-09-25 — the CHAINED census arm: scan each library as a dependency of a generated consumer (SOUNDNESS R671/R672/R673) (released 2026-09-30 as 0.39.3)

**`bin/corpus-chained.sh` + `bin/corpus-chained/ConsumerGen.java` + `bin/corpus-chained-judge.py` —
the second arm SOUNDNESS R668 asked for.** Every census so far ([[R662]] rust, [[R665]] java) scanned
its libraries STANDALONE, so it was structurally blind to the whole ⟨0.39⟩ chained-dispatch rung —
which is what most of the last month of engine work was about. [[R595]] is the proof and it SHIPPED in
0.39.2: adding a pure default to a library deleted a real `Fs` from *every consumer*. That defect
cannot exist in a standalone scan, so the census measured R595 as "zero movement" and that said
nothing at all about the fix.

**The consumer is GENERATED, not hand-written.** At 452 artifacts a hand-written consumer is not an
option and ⟨0.39⟩ obligation 3 is mechanical, so `ConsumerGen` reads each jar's public API by
reflection — the JDK's own binary→source name mapping and its own erasure, never a reimplementation
of either (brief §G) — and emits the two shapes the rung is about: a DISPATCH probe per public
interface/abstract class that takes it and calls each declared member ([[R608]]/[[R530b]]), and a
FIELD probe per public static non-final functional-interface field that reassigns it to an effectful
implementor and then calls into the library ([[R595]]). **The consumer bytecode is built ONCE and
shared by both arms**, so the only variable between them is the engine jar.

**BOTH HALVES MOVE TOGETHER.** PRE = pre-engine library report + pre-engine consumer scan; POST =
post + post. [[R608]]'s own row measured that the producer and consumer halves are not separable, and
a fixed library report read by a varying consumer engine measures a mixed engine.

**ABSENT IS NOT PURE, and it is in the judge before any number is quoted.** A generated probe with no
consumer row is a POSITIVE PURITY CLAIM about a function the engine was handed, so the judge accounts
for every probe in four states with ABSENT in its own column. [[R636]] is this exact trap one repo
over — PART 92's `judge()` renders a missing entry as `eff=∅, unknown=False` and two arms pass
unconditionally on it.

### The measurement — candor-java, fix-only window `687157f..04eb782` (13 commits, ZERO rung)

117 of 118 census jars generated a consumer; **112 entries carry one** (six declare no public abstract
type and no reassignable functional field at all — `checker-qual`, `commons-csv`,
`error_prone_annotations`, `jakarta.annotation-api`, `lombok`, and the R666-unfit `okio` — they are
NAMED and dropped, not tolerated with `--allow-fail`). **9,671 probe files, 9,664 class files, 71,044
call lines; 97 javac lines and 8 files dropped by the recovery loop.**

                          CONSUMER (this arm)      STANDALONE (R665)
      function                    139  (0.719%)          567  (0.0816%)
      class                       139  [degenerate]      163
      package                      54                      7
      artifact                      3                      0
      CONCRETE LOST                 1                      0
      entries that moved     33 of 112              23 of 118

**So the answer to R668's question is YES, at package scope and past it.** The same thirteen commits
that move SEVEN package gates and ZERO artifact gates when the libraries are scanned standalone move
**54 package gates and 3 artifact gates at the consumer** — and the function-scope RATE is 8.8× higher
per analysed unit. Dependency-boundary soundness is a user-visible property, and the standalone census
cannot see it. `class` is degenerate here by construction (one probe method per probe class) and is
reported as such rather than quoted.

**Attributed the same way R665's was, and to the same commit.** Bisected across the five engine jars
spanning the window on four entries: **24 of 24 consumer flips land on `d17dc66` alone** — R530b, *a
lambda was never an implementor*. `1d51e23`, `d6419ae`, `18752cb` and `04eb782` move nothing on those
entries.

**An honest negative on R595 itself.** The R595 SHAPE — a public static non-final field of functional
type — occurs **5 times in 117 real libraries**, and none of the five moved across the window. R668
said the census was blind to R595; that is true, and the chained arm adds the other half: the shape is
also rare. The fix is real — the calibration below reproduces it — but no corpus of this size was ever
going to price it.

### What the arm found: SOUNDNESS R672

**A whole-package Classifier rule REPLACES the report-chaining join, so a consumer's report contradicts
the dependency report it was handed — silently.** The single CONCRETE-LOST row is
`candorgen.org.eclipse.jgit.hooks.C_GitHook.dispatch`: PRE
`['Clock','Env','Exec','Fs','Log','Net','Rand','Unknown']` with `unresolved: true`, POST `['Exec']`
with `unresolved: false`. **The library's own published row for `org.eclipse.jgit.hooks.GitHook.call`
is byte-identical in both arms** — eight effects, `unresolved: true` — so this is entirely the
consumer-side join. Gated, calibrated in both directions: `deny Fs <qual>` PRE **1** → POST **0**;
`deny Fs Unknown <qual>` also 1 → 0 (the disclosure goes too); `deny Net` 1 → 0; and the control
`deny Exec <qual>` is **1 on both arms**, so the scan still judges the qual.

Bisected to the span `mid(687157f)..1d51e23`, whose only `src/` commits are R498's two
(`97212f3`/`f2749b1`), which charge `org.eclipse.jgit.hooks` WHOLE-PACKAGE. Widened past the trigger
(brief §9) with a hand consumer: it is **not** dispatch-specific — a direct `PreCommitHook.call()` and
a `Hooks.preCommit(r,o).call()` collapse identically, and `PrePushHook.setRefs` — which that commit's
own message says is deliberately NOT carved out — goes `['Unknown']` → `['Exec']`. **f2749b1's own
commit message says why nobody saw it: *"CORPUS REACH IS ZERO (only jgit's own jar references
org/eclipse/jgit), so the A/B is SAFETY-ONLY."* A generated consumer references it.** Boundary stated:
all 9,672 probe quals across 112 jars were checked, and jgit hooks is the only owner in this corpus
with a whole-package rule whose dependency row is richer than the rule.

### Calibration, in this commit (brief §1b)

`corpus-chained.sh calibrate` builds two chained fixtures, each with a ONE-VARIABLE control, and
refuses unless each reads PASS on PRE and FAIL on POST. **On the measurement's own jar pair**
(`mid` = 687157f, candor-java 0.38.3 spec 0.39 -> `post` = 04eb782, 0.39.2):

    == R595 — a consumer reassigns a library's public static callback field
       library WITH default       PRE  exit=0 ROW inferred=[] unresolved=False
       library WITH default       POST exit=1 ROW inferred=['Fs'] unresolved=False
       control: NO default        PRE  exit=1 ROW inferred=['Unknown'] unresolved=True
       control: NO default        POST exit=1 ROW inferred=['Fs','Unknown'] unresolved=True
    == R530b — a consumer dispatches on a dependency's interface, holding no implementor
       dep implementor: LAMBDA    PRE  exit=0 ROW inferred=[] unresolved=False
       dep implementor: LAMBDA    POST exit=1 ROW inferred=['Net'] unresolved=False
       control: ANON CLASS        PRE  exit=1 ROW inferred=['Net'] unresolved=False
       control: ANON CLASS        POST exit=1 ROW inferred=['Net'] unresolved=False

**And the RED, because a gate that has never failed has not been shown to be a gate.** Run with the
two arms IDENTICAL it refuses, in both directions — `post,post`: *"FAIL — the PRE engine does not PASS
this consumer; the arm cannot see R595"* and the same for R530b, exit **1**; `18752cb,18752cb` /
`1d51e23,1d51e23`: *"FAIL — the POST engine does not FAIL this consumer"*, exit **1**. The ABSENT path
is exercised too: with `pre` (0.34.0) as the R530b PRE the lambda arm reads `exit=0 ABSENT`, and the
judge labels it ABSENT rather than folding it into pure.

### The bucket-1 prediction, run against the real gate

`corpus-chained.sh validate` is part of the instrument, because a bucket count is a PREDICTION about a
gate and R665's own row ran the gate before quoting one. Two categories, the second being the control
that makes the first mean anything:

- **category 1** — a bare scoped `deny <E> <qual>` over a sampled bucket-1 qual: **12 of 12 moved
  PRE 0 -> POST 1**, over amqp-client, assertj-core, ehcache, groovy, guava, hibernate-core,
  jetty-server, maven-core, jgit, reactor-core and spring-web.
- **category 2** — a sampled bucket-2 (disclosure-only) qual: the bare `deny Net <qual>` must NOT move
  and `deny Net Unknown <qual>` must: **12 of 12** (`0 -> 0` bare, `0 -> 1` with `Unknown`), over
  amqp-client, commons-lang3, junit-jupiter-api, kafka-clients, opencsv and spring-core. **0
  mispredictions in 24.**

The bare form is not cosmetic: where PRE already disclosed `Unknown`, `deny <E> Unknown` is red on BOTH
arms and reports no flip at all, so the `Unknown`-inclusive form would have hidden most of the 139.

**A premise correction worth recording.** `jars/pre.jar` is candor-java **0.34.0 (spec 0.34)** — the
WIDE window's PRE, not the fix-only one; the fix-only PRE is `mid.jar` (0.38.3, spec 0.39 = 687157f).
Calibrating against `pre.jar` would have shown R595 as `['Unknown']`/exit 1 on both arms and read as
"the arm cannot see it". Run for completeness, the WIDE window (0.34.0 -> 0.39.2, SIX rungs) moves
**2,863 function / 2,432 package / 52 artifact** at the consumer with **11 CONCRETE LOST** — reported
as a separate arm, not merged with the fix-only figure.

## 2026-09-22 — the 0.39.2 family cut: both scoped pins cleared, and six tool defects (released 2026-09-22 as 0.39.2)

**`ENGINE_PIN` moves to 0.39.2 and BOTH per-engine pins are CLEARED** (`bcb4330`, after the engines were published — a pin names a published artifact, never a promised one). `ENGINE_PIN_TS` and
`ENGINE_PIN_RUST` each held `0.39.1` from their own scoped patch, and a non-empty per-engine pin
SILENTLY beats `ENGINE_PIN` — the trap that nearly shipped java 0.36.2 behind a 0.37.0 front door.
Each pin's own comment instructed this. `bin/pin-currency.sh` now names a live scoped pin on every run
so the instruction is not the only thing standing between the pin and the next cut.

**The generated stub for this entry said "No change to the umbrella's own surface". That was false, and
it is the same false claim the 0.38.1 cut's stub made** — recorded then as *"the umbrella IS the payload
here"*. Rewritten rather than published, because a changelog entry asserting a negative is read as a
statement that someone checked.

What the umbrella actually ships in this cut, all of it tooling that failed in the direction of looking
correct:

- **`release-preflight.sh` [10] blocked the release step over the absence of the thing that step creates
  (SOUNDNESS R545).** `release-audit.yml` derives its version from `ENGINE_PIN` and runs `release-verify`
  against it, so between step 6 (the pins move to $VER) and step 7 (the umbrella `v$VER` release is cut),
  its `candor:v$VER` row cannot resolve. [10] read that red as a statement about HEAD and refused step 7.
  The first fix I planned — denylist the workflow by NAME — was unsound and was rejected in review:
  release-audit also live-smokes the published artifacts, so a name denylist would wave through a DRAFT
  engine release or a 404'd jar at exactly the moment that matters, which is the 0.24 class with a better
  error message. What landed instead RE-RUNS THE AUDIT'S OWN INSTRUMENTS and demands they pass now — the
  red is advisory only if every red is `release-audit` (a `corpus` red still blocks), the pins have moved,
  `v$VER` does not yet exist, and both `release-verify --only <set minus candor>` and `pin-currency.sh`
  pass at that moment. Calibrated 1 advisory / 4 blocking, including an injected draft engine release.

- **`release-preflight.sh` [10] called a PUSHED commit `NOT PUSHED`, and it is the sibling copy of a
  defect already fixed next door (SOUNDNESS R544, the same class as R505).** `git merge-base
  --is-ancestor HEAD "@{u}"` — but `@{u}` is unset on six of the seven family repos, so `!` turned
  `fatal: no upstream configured for branch 'main'` into a confident verdict about a commit that
  `origin/main` equalled and the GitHub API returned. `bin/ci-watch.sh` was corrected on 2026-09-18 and
  its fix was never ported here; the corrected copy's own comment warns about the trap this one hit.
  It stayed latent because the branch is only reached when a HEAD has NO CI run at all — which is what a
  pins-only or CHANGELOG-only commit produces, so **the defect was waiting for the last rung of a release
  ladder**, and it stopped this one. It fails CLOSED (a false STOP, not a false GO), which is why the
  cost was an hour mid-cut rather than a bad release. Fallback chain is now ci-watch's, in the same
  order: `@{u}`, else `origin/<branch>`, else `origin/HEAD`.

- **`bin/gates.sh` omitted whole gates from its own runnable list.** A bare script invocation inside a
  multi-line `run:` block was printed as one of ~100 `~` lines — `conformance/run.sh`, the four-way
  suite the family's cross-engine guarantee rests on, was one of them, as was candor-swift's real suite
  `bash smoke.sh`. Eleven across the family, now named under "RUN THESE BY HAND".
- **…and my first version of that put them on the EXECUTABLE column**, where `gate-run.sh` `eval`s them,
  so `bash smoke.sh   (in workflow: ci.yml)` became a syntax error reported as three FAILING gates. The
  comment beside it claimed they were deliberately not on that column. A safety sentence false on
  arrival, in the same commit as the code it described.
- **`bin/pin-currency.sh`** — a new standing check: does every cross-repo pin name the LATEST PUBLISHED
  version? `release-preflight [3]` only asks whether a pin names the version being CUT, and
  `release-audit` only whether the artifact it names still exists; neither notices a pin four rungs
  behind. It found `candorJavaVersion` at 0.38.3 on its first run. Its own first version did not check
  the per-engine pins its CHANGELOG entry claimed it checked — corrected in place.
- **`AGENT-CORPUS-BRIEF.md` §1b** — a new or edited gate lands with its calibration in the same commit.
  Four instruments were found vacuous in one day and every one had been written or edited that day,
  while a seeded sample of untouched instruments fired 7 of 7.
- **`CLAUDE.md`** — two traps that each cost real time: `pgrep -f <pattern>` in an until-loop matches
  the waiting shell itself (three stuck waits, each indistinguishable from a slow job), and a RELATIVE
  scratchpad path in an agent brief puts the litter inside a git repo (203 MB, with the agent honestly
  reporting it had written nothing to any repo).
- `integrations/vscode` and `integrations/jetbrains` pins moved to the engines this cut publishes.
- **`release.sh` step 7 REFUSED to cut the umbrella until the pins agreed**, naming all four mismatches:
  *"Cutting the umbrella now ships a 0.39.2 front door that installs the wrong engines."* The tarball
  carries the front door and Homebrew hashes it, so the refusal is the only thing between a green release
  and a front door that installs 0.39.0/0.39.1. It refused AFTER the unyankable crates step, which is the
  correct order: a bad pin is fixable, a published crate is not.
- **And then `preflight [5b]` refused the re-run**, because the pin commit touched `bin/candor`, `adopt/`
  and `integrations/` without touching this file. `release.sh` had printed that warning verbatim before
  the first run — *a pins-only commit makes the re-run die at the gate, AFTER the engines are published* —
  and I reasoned past it on the grounds that the section above already described the bump. It did, but
  [5b] compares COMMITS to the changelog, not prose to intent. This line is the fix.
- **`release-preflight [7c]` collided with §1b, and the collision was mine.** [7c] flags a commit message
  carrying spliced build output, because backticks in a `-m "…"` message are executed before git sees
  them — it happened four times on 2026-08-19, one message shipping *"`test result: ok. 38 passed;` in
  the middle of a sentence"*. §1b, added today, REQUIRES a gate's calibration in its own commit: paste
  the RED line, then the green. Four correct commits were therefore flagged as damaged. The
  discriminator is in the original incident rather than invented: damage is bare, unindented and
  unquoted; a human writes an INDENTED block or a `backticked` span. [7c] now strips both before
  looking, and is calibrated in both directions — a bare mid-sentence splice still fires.

## 2026-09-21 — `ENGINE_PIN_RUST` → 0.39.1 (a CARDINAL SIN shipped in the 0.39.0 crates)

**SOUNDNESS R525.** Adding an unrelated `deny Unknown[<a `.candor/config` alias>]` beside `deny Net` made
`candor-scan` 0.39.0 exit **0 `policy ✓`** where `deny Net` alone exited 2 — and erased the ⟨0.30⟩
disclosure that made it red: `outOfScope` ABSENT, `scannedUnder` ABSENT, every `excluded[].peeked` flipped
to `false`. The peek parsed the policy with the alias-LESS `parse_policy` while the gate used
`parse_policy_with_aliases`, so the alias was an unrecognised reason-class, the parse went fatal, and the
fail-closed verdict never armed. A half-converted call site: `parse_policy_silent` had already landed a few
lines away while its two siblings stayed bare.

Of 1,593 crates.io registry crates, 108 gain a non-empty `outOfScope` under the fix and **56 flip exit 0 →
exit 2**. Ground-truthed from source rather than from candor: serde_json 1.0.151 `tests/test.rs:1644`
really does `TcpListener::bind("localhost:20000")`.

**`ENGINE_PIN_RUST="0.39.1"` is what makes the fix reachable.** The comment block above that pin records
the measurement it comes from: on the 0.38.4 redaction republish, HEAD was clean and the registry was
clean and this door was *still* installing the affected version. A fixed artifact reaches nobody through a
pinned installer until the pin moves.

⚠ **THERE ARE NOW TWO LIVE SCOPED PINS** — `ENGINE_PIN_TS=0.39.1` and `ENGINE_PIN_RUST=0.39.1` — against a
family line of 0.39.0. Both silently beat `ENGINE_PIN`, and both must be cleared at the next family cut;
that trap nearly shipped java 0.36.2 behind a 0.37.0 front door.

**`bin/pin-currency.sh` now checks the per-engine pins, and a correction: this entry first said it
"reports both as AHEAD". It reported neither — the table had no row for either, because that table is
asserted equal to `release-preflight`'s `checkpin` set and preflight handles the per-engine pins through a
different loop. I asserted a behaviour of my own instrument without running it against the case, which is
the same shape as a comment asserting safety.** They are checked in a separate section now, so neither
assertion is weakened: each is resolved against its own registry (`ENGINE_PIN_TS` → npm,
`ENGINE_PIN_RUST` → crates.io), printed every run as *"SCOPED, differs from ENGINE_PIN …; CLEAR IT AT THE
NEXT FAMILY CUT"*, and FAILED if it falls behind its registry or names a version that was never published.
Calibrated in both directions. An empty pin is explicitly *not judged* rather than silently passing.

Also fixed while calibrating it: crates.io refuses a request with no `User-Agent`, and `curl -f` turns
that into the same non-zero as an unreachable network — so the rust row read INCOMPLETE against a crate
that was sitting there perfectly. An unsent header and a dead registry are the same exit code, which is
why INCOMPLETE must never read as a pass.

Now pinned four-way so it cannot recur unseen: PART 55 gained a `deny-unknown-alias` shape (candor-spec
`ccf3b6b`). Every prior `Unknown[…]` shape named a BUILTIN class, so no arm had ever needed the project's
config and the whole ⟨0.19⟩ alias class was unreachable by the matrix. The new shape is calibrated against
the pre-fix binary, and it immediately found a second engine — candor-java exits 2 with an empty
`outOfScope` on the same shape (R526), fail-closed, declared in PART 55's new XFAIL table.

Not verified by reading the pin: `bin/candor.test.sh`'s rust default-route CONTROL row was **measurably
vacuous** while `ENGINE_PIN_RUST` was empty — it compared a number against itself. With this pin set it
discriminates: patching the rust route to ignore the declared pin now reddens it, and did not before.

## 2026-09-21 — `bin/pin-currency.sh`, and the stale pin it found on its first run

**A new standing check: does every cross-repo pin name the LATEST PUBLISHED version of the artifact it
pins?** That is a different question from `release-preflight [3]`, which asks whether a pin names the
version being CUT — the right question on release day and blind the rest of the time, because between
cuts there is no `$WANT_VER` and nothing asks anything.

**It found `candorJavaVersion=0.38.3` in the JetBrains plugin against a published candor-java 0.39.0**,
bumped here. The plugin downloads and embeds that jar for its post-build hook, so a stale pin runs a
rung-old ENGINE against the user's build. It had missed the entire 0.39.0 family cut.

This class has now been found by a person twice and by a gate zero times: at 2026-08-16 both IDE pins
sat at 0.16.0 while candor-ts was 0.28.2 — twelve rungs — and the remedy was to register them in [3],
which closed release day and left the between-cuts case open. At the 0.39.1 cut `candorTsVersion` was
0.38.3 in both integrations. **The vscode drift gate did not catch that either, because it compares the
extension version against `candorTsVersion` and both had gone stale together: a gate comparing two
values that move together cannot catch them both being stale.**

Three states, not two — a network failure is INCOMPLETE and exits 2, never folded into pass or fail
(the R470 rule, already applied to the rust asset pin). AHEAD is reported and is not a failure: a scoped
patch legitimately puts one engine ahead of the family line, which is what `ENGINE_PIN_TS=0.39.1` is.
`--selftest` asserts the pin set matches `release-preflight`'s `checkpin` set, so the two lists cannot
silently diverge, and proves the version comparator can actually say 0.38.3 < 0.39.0.

## 2026-09-21 — `ENGINE_PIN_TS` → 0.39.1 (the R519 scoped patch)

**v0.39.0 shipped a cardinal sin in candor-ts and it was live on npm.** SOUNDNESS R519: minting a
structural member moved its body OUT of the enclosing unit, so a function building a structural
implementor of a **dependency's** interface disappeared from `functions[]` altogether — which SPEC §2
rule 3 reads as a positive purity claim over code the engine had read. Bisected to candor-ts `54d76a6`
(the R512 fix); v0.38.3 and earlier are clean, as are rust, java and swift.

**`ENGINE_PIN_TS="0.39.1"` is the whole point of the scoped cut.** Left empty it falls back to
`ENGINE_PIN=0.39.0` and every `candor update` keeps fetching the broken engine. ⚠ **CLEAR IT AT THE
NEXT FAMILY CUT** — a non-empty per-engine override silently WINS over `ENGINE_PIN`, which is the trap
recorded against the ⟨0.37⟩ cut and again against `ENGINE_PIN_RUST`.

`integrations/vscode`'s and `integrations/jetbrains`' `candorTsVersion` move to 0.39.1 as well. Both
were still at **0.38.3** — they had lagged the 0.39.0 family cut entirely, which no gate had caught
because preflight [3] only asserts the pin names the version being CUT.

Verified end to end rather than by reading the pin: the umbrella with no env override now reports the
enclosing `<module>` unit carrying `Rand` on a fixture where 0.39.0 dropped it, and
`npx candor-ts@0.39.1 --version` answers `candor-ts 0.39.1 (spec 0.39)`. The front door `ENGINE_PIN`
stays 0.39.0 — a scoped cut cannot move the family line, so brew and `candor update` keep installing
0.39.0 for every other engine, which is correct: they have no defect to fix.

## 2026-09-20 — the ⟨0.39⟩ chained-dispatch cut (released 2026-09-20 as 0.39.0)

**`ENGINE_PIN` moves to 0.39.0**, with `adopt/candor.yml`'s `CANDOR_JAVA_VERSION` and
`adopt/candor-digest.yml`'s agents pin. Every target was RESOLVED before being pinned to, not just
spelled: the java jar URL and the agents tag both return 200, all four crates report 0.39.0 on
crates.io, and `npm view candor-ts@0.39.0` answers. **A pin naming a URL is not the URL existing** —
at 0.24 preflight passed green over a `jbang-catalog.json` whose download 404'd.

**`ENGINE_PIN_RUST` is CLEARED**, which is what its own comment instructed at the next family cut. It
held `0.38.4` for a REDACTION REPUBLISH rather than a feature bump — candor-query 0.38.3 and earlier
carry a doc comment naming a private client, and Cargo packages SOURCE unlike javac — while java, ts and
swift had no 0.38.4 and stayed on `ENGINE_PIN`. **A scoped pin left behind after the family catches up is
worse than no pin**: it silently holds one engine back while `candor --version` reports the family line,
and `release-preflight` reads the DECLARATION, not the resolved value.

Umbrella surface changes in this window, none of them engine behaviour:

- **`bin/assert-audit.sh` gains `--tree`** — a standing census of safety assertions rather than a diff
  audit. The tool had only ever looked at a commit RANGE, so a false assertion that survived its own
  commit was invisible forever after; measured on `fd4199c`, where it printed the false clause and
  PASSED because tests changed in the same range, and that clause then lived in the tree six days.
  Deliberately not a gate — candor-java alone ships hundreds of such lines.
- **`bin/ci-watch.sh` no longer reports NOT PUSHED for a pushed commit.** `@{u}` fails on six of seven
  repos (no upstream configured for `main`) and the old fallback `origin/HEAD` is set in none of them, so
  `--is-ancestor` errored and the `!` turned that error into a confident verdict — in the window right
  after a push, which is exactly when a reader believes it.
- **`release-preflight` check [2] was vacuous on any bump that is not exactly one rung.** It scanned for
  a leftover `spec <FLOOR-1>` and nothing else, so the 0.21 → 0.23 jump looked for `spec 0.22`, a string
  that never existed, while the real signature went unscanned. It now spans the last released tag up to
  FLOOR-1.
## 2026-09-16 — a cardinal-sin wave in the rust and swift engines (released 2026-09-16 as 0.38.3)

No change to the umbrella's own surface — `adopt/`, `integrations/`, `fingerprint/` and `bin/candor` are
as they were at 0.38.2. This entry exists because the engines moved and `ENGINE_PIN` follows them, and
because a release with no notes of its own would otherwise publish under the PREVIOUS release's notes.

What the engines fixed, all measured over the 1,561-crate registry corpus with **REMOVED 0** on every arm:

- **rust R451** — a method chain attributed to the BASE type. `tokio_postgres::Client::cancel_query`
  opened a TCP connection and read PURE; so did `sea_orm`'s DB queries and `async_process::ChildGuard::drop`.
  ADDED 1,297 / CHANGED 2,254, and independently confirmed days later by the weekly coverage gate on Linux,
  which named the same functions and reported `0 regressed`.
- **rust R452** — a typed call resolving to NO UNIT was dropped with no `Unknown`, no `unresolved`, no
  reason. ADDED 8,626 / CHANGED 8,369. The narrowing is the work: hedging every unresolved typed call
  would have hit 14,409 callers across 230 of 250 crates, and the shipped cost is 1.44% of analysed units
  against the 4.88–7.02% R190(c) priced and DECLINED.
- **rust R454** — a map's CONCRETE value was never an element, so `HashMap<String, Box<dyn Doer>>` charged
  while `HashMap<String, G>` was silent. Which silence you got depended on whether the value happened to be
  a trait object.
- **swift R390** — `privacy-manifest --verify` told a Bonjour app it needed no
  `NSLocalNetworkUsageDescription`, returning `ok:true` against an empty `Info.plist`. A false verdict a
  user acts on, not merely a missing row.
- **swift R349 / rust R349** — a fold over an effectful element read pure in both engines. Now pinned
  four-way by conformance **PART 90**.

- Cross-repo pins moved to 0.38.3 after the engines published, each RESOLVED rather than string-matched:
  `ENGINE_PIN`, the `adopt/` java + agents pins, `jbang-catalog.json` (HTTP 200), the VS Code
  `candorTsVersion` (and the extension `version`, which must track it), and both JetBrains pins. All four
  per-engine overrides remain EMPTY — `ENGINE_PIN` alone names the line.

**Also recorded and NOT shipped:** BACKLOG §6d S2 (charge-at-construction) was built, priced over 1,561
crates and REJECTED — 551 hard-effect fabrications against 7.5 rows closed, concentrated in the RAII crates
people gate against. It ships default-OFF behind `CANDOR_CHARGE_AT_CTOR` so the next re-price is one
command rather than a rebuilt experiment.

## 2026-09-15 — the front door reaches Homebrew, and Rust stops needing a toolchain (released 2026-09-15 as 0.38.2)

The front-door pass in the two entries below reaches Homebrew users for the first time, and the Rust
engine stops requiring a toolchain. Highlights, with the detail in those entries:

- **`candor update` no longer looks hung or misreports what it installed** — one live progress line for
  the Rust build instead of ninety, rendered independently of the log poll (at 1fps it read as a stalled
  program), naming the crate being built; colour, and a persistent form for terminals that do not animate.
- **`candor doctor` 15.6s → 0.6s.** The end-of-update pause was never the build: `grep -v` filtering
  AFTER a `find` walk instead of `-prune`. Verified the prune does not change the answer.
- **`candor scan` self-heals a missing JVM engine**, as the other three arms already did.
- **`candor update rust` prefers a prebuilt binary** — which candor-rust 0.38.2 now publishes, so the
  Rust engine no longer needs a compiler on the user's machine.
- **`candor init` reads the JVM build system** instead of assuming Maven, and will not write a rule-less
  policy.
- **Shadowed installs resolve to a real path, or say they cannot**, instead of reporting a guess.
- Release tooling: `release-verify` understands per-engine pins without excusing a genuine mismatch.
- **All per-engine pin overrides are CLEARED** — `ENGINE_PIN` alone names the line at 0.38.2, which is
  the reason this is a full family cut rather than a scoped one: `ENGINE_PIN` must name a version every
  engine has published, and a non-empty per-engine override silently beats it.
- Cross-repo pins moved to 0.38.2 after the engines published, each RESOLVED rather than string-matched:
  `ENGINE_PIN`, the `adopt/` java + agents pins, `jbang-catalog.json` (HTTP 200), the VS Code
  `candorTsVersion` (and the extension `version`, which must track it), and both JetBrains pins.
- Staged by `bin/release-stage.sh 0.38.2` (23 sites across 7 repos: crate versions, inter-crate deps,
  `Cargo.lock`, the gradle version, `UMBRELLA_VERSION`, and each engine's changelog heading).

## 2026-09-15 (later) — two false greens found by testing the paths nobody tests (released 2026-09-15 as 0.38.2)

**`release-verify` was permanently red after a scoped patch — and then permanently green for anything.**
Run at the family line after the 0.38.1 rust cut, it reported all four crates as failures for sitting at
0.38.1: the version the front door pins them to, deliberately. A verifier that cries wolf after every
scoped cut is one nobody runs, and this is the release ladder's **last** step, the only one that resolves
artifacts rather than matching strings.

It now reads the pin as the authority and says so in the row — `✔ candor-report 0.38.1 (pinned separately
from the family line 0.38.0)`. **The first version of that fix was worse than the bug**: the pin excused
*any* mismatch, so `release-verify 0.38 0.99.0` passed. The pin explains a crate sitting above the family
line; it is not a licence to ignore the version under test. Guarded to apply only when the version being
checked *is* the family line, and calibrated three ways: family line accepted with its reason, `0.99.0`
correctly failed, scoped form exact.

**`candor init` hardcoded Maven for every JVM project.** `BUILD="mvn -q compile"`, `TARGET=
"target/classes"`, regardless of what the repo actually uses — so a Gradle project and a plain-`javac`
one both got a `.candor/run` whose first execution died with `mvn: command not found`, exit 2. It fails
closed and says *"this is NOT a gate verdict"*, which is the right direction, but a command that sells
itself as *stand up the gate in one command* wrote a gate that could not run. The build system is
visible in the directory, so `init` now reads it: `pom.xml` → Maven, `build.gradle`/`.kts` → Gradle,
loose `.class` files and neither → no build step at all, unknown → Maven as the commonest default.

**All four engines are now calibrated in BOTH directions after `init`** — a fresh project's first
`.candor/run` exits 0, and a formerly-pure function that gains `Fs` fails it:

| engine | first run | after a regression |
| --- | --- | --- |
| TypeScript | 0 *(was 2)* | `AS-EFF-005`, exit 1 |
| Rust | 0 | `AS-EFF-005`, exit 1 |
| JVM | 0 *(was 2)* | `AS-EFF-005`, exit 1 |
| Swift | 0 | `AS-EFF-005`, exit 1 |

Both of those "was 2" figures are the same shape: a setup command producing a configuration that fails
its own gate, in two different places, found only by running `init` on each engine rather than on one.

**`candor update` printed `✘ cargo install failed` and exited 0.** Every other engine arm sets the
command's exit status on failure; the rust arm printed the ✘ and returned success, so a script, a CI step
or an `&&` chain after it saw a clean run over an engine that had not installed. **It was invisible until
a REAL cargo failure was forced** — the synthetic stub used to test that path only ever exercised the
printing, never the status. Fixed, and checked both ways: a failed install now exits 1, a good one still
exits 0.

**`candor init` generated a configuration that fails its own gate.** The policy proposer writes a
COMMENTS-ONLY file when it finds no layering to propose — *"no clear layering under a common package
prefix"* — which is the normal outcome for a single-module project. `init` wired that into
`.candor/config` regardless, so the very first `.candor/run` exited **2**: the engine refuses a rule-less
policy, correctly and by design, because a gate with no rules cannot have caught anything and reporting
`ok` would be indistinguishable from one that ran and found nothing.

The engine's refusal is right; creating the state it refuses is the defect — and it is the same rule this
family already records elsewhere, hit in a second place. `init` now wires the policy only when the file
has a line that is neither blank nor a comment, and says plainly what it did not wire and how to turn it
on later. First gate run: **exit 0, was 2.** Verified not to be a vacuous pass — the baseline gate still
catches a formerly-pure function gaining `Fs` (`AS-EFF-005`, exit 1) — and a policy that *does* have
rules is still wired.

## 2026-09-15 (later) — `candor update`: one flashing line, not ninety (released 2026-09-15 as 0.38.2)

**The shadow resolver no longer invents a path.** If `command -v` failed it fell back to the bare command
name and printed that under `runs:` as though it were a location — a claim about the filesystem derived
from a *failed* lookup. It now resolves to a real path, falls back to the written path if that is
executable, and otherwise says plainly that the engine no longer resolves. Calibrated three ways: a real
shadow reports the shadowing binary's true version and both paths; no shadow reports the installed
version and stays quiet; an engine that vanished between install and check is reported as such rather
than guessed at.

**Confirmed working on the machine that had the defect.** `candor update swift` reported
`✔ candor-swift 0.27.0` — the version that would actually run — beside the 0.38.0 it had just
downloaded, and named both paths. Before this change that line read `✔ candor-swift 0.37.0`: a confident
claim about a binary that would never execute. After removing the shadowing copy, `candor doctor` reports
**all installed engines agree on spec 0.38**, with rust deliberately ahead at 0.38.1.

**The duplicate was the DESIGN, not the terminal — reported from iTerm, which animates carriage returns
perfectly well.** A timed milestone is printed directly ABOVE the live line, so both rows carry the same
fields, and while one crate compiles for 17 seconds only the clock differs between them. *Every* terminal
shows that pair. Four of the five attempts before this one were guesses about the terminal — detect Warp,
invert the default, keep an allow-list — and the terminal was never the problem.

The two modes no longer overlap:

- **fancy** (default): live line, plus durable rows **only at phase changes** (`→ building candor-query`).
  The live line already shows the crate, count and clock continuously; a timed snapshot of it, printed
  above itself, adds nothing and *is* the duplicate. Verified on a real cargo log: 2 newlines, 189
  carriage returns — two durable rows, one animating row.
- **plain**: timed durable rows, no live line — for terminals that do not repaint mid-command, for CI,
  and for anything redirected.

**The long silent pause at the END was not the build at all — `candor doctor` took 15.6 seconds.** It is
the same code that closes every `candor update`, which is why the wait kept appearing after the ✔ with
nothing on screen. The cause: the source-drift check filtered `target/`, `.build/` and `node_modules/`
with `grep -v` **after** the walk, so `find` still descended into all of them and then threw the results
away. Measured on candor-rust alone: **2.6s to reach 590 files, against 0.0s for 297 with `-prune`**.
Across four engines that is the whole pause. **Filtering output is not the same as not walking.**

`doctor` now runs in **0.6s**, and the prune is verified not to change the answer — the newest-source
timestamp is byte-identical for candor-rust, candor-swift and candor-ts with and without it, which is
the check that matters, since a faster wrong answer would be worse than a slow right one.

**And `auto` now defaults to PLAIN.** An in-place line is only an animation where the terminal repaints
mid-command; elsewhere it persists as its own row, so the durable milestone and the live line arrive as
two rows with the same text — read, correctly, as duplication, and reported four times. Plain output is
clean and informative everywhere; fancy is strictly nicer only where it genuinely animates, and that set
is small and namable (`iTerm.app`, `Apple_Terminal`, `vscode`, `ghostty`, `Alacritty`, `kitty`).
Defaulting the other way meant every unrecognised terminal got the broken-looking one.

**The spinner ran at 1 fps, which reads as a stalled program — the exact impression it exists to
prevent.** The loop polled the log and redrew together, once a second. Those are now two rates: the
spinner redraws ~8×/second while the log is read once a second, so the cost is unchanged (one
`grep`/`tail`/`date` per second, not eight — the expensive part is reading the log, not printing a
line). Measured by counting carriage returns in the raw output: 24 frames in 3 seconds, up from 1 per
second. Plain mode has nothing to animate and stays on the one-second tick.

**The long silent stretch now says the one useful thing there is to say.** `cargo` compiles the root
package LAST, so when the crate being compiled *is* the package being installed, that is the final crate
of that build — and it is the big one. Instead of repeating the count while only a clock moves:

```
           ·  0:14   candor-scan               final crate
           ·  0:19   candor-scan               final crate · 5s
           ·  0:24   candor-scan               final crate · 10s
```

"Nearly done" rather than "still here", and it is true rather than reassuring.

**`CANDOR_PROGRESS=plain|fancy|auto`**, because guessing at the terminal cost three rounds of this. A
terminal that repaints a command's output as a block never shows the in-place line, so the durable
milestone and the live line arrive as two near-identical rows — one line that was supposed to overwrite
itself, read as a duplicate. `plain` drops the animated line and prints durable lines twice as often;
`fancy` forces the animation; `auto` picks plain for terminals known to render in blocks. **The override
exists because terminal detection is a guess and the person running it always knows better.**

**"Why so many candor-scans?" — a good question with a measurable answer, and both halves of it were
wrong in the output.** Measured on a real run: `Compiling candor-scan` appears **once**. The repeated
milestones were one long compile — the last and biggest crate of that build — which the per-crate clock
now says. But two other things were genuinely misleading:

- **`cargo install` runs one build PER BINARY.** `Installing candor-scan`, then `Installing
  candor-query`, so every shared dependency compiles twice and the crate list appears to restart from
  `serde` for no visible reason. Each phase now announces itself: `→ 0:16   building candor-query`.
- **The count was compile STEPS, not crates** — 48 lines over **34 distinct crates** on that run. It
  told the reader it had built 48 crates when it had built 34, most of them twice. Both the live tally
  and the summary now count distinct crates, so they agree with each other and with the truth.

```
           →  0:03   building candor-scan
           ·  0:13   toml                      25 crates
           →  0:16   building candor-query
           ·  0:26   candor-query              34 crates
           built 34 crates in 0:30
```

**Two more, both from watching it run rather than from a test.**

*Alignment.* The milestone line and the live line had drifted apart — one space after `·` against two
after the spinner, a fixed 24-wide crate column against a dynamic one — so consecutive lines started
their crate names in different columns. One geometry now, computed once: marker, two spaces, `m:ss`,
three spaces, crate, two spaces, tally. Verified by column position: marker@11, clock@14, crate@21 on
both kinds.

*The end of a Rust build looks hung, and it is the worst moment for that.* The last crate is usually
the big one — `candor-scan` alone took 20 seconds — and during it **both** the name and the count
freeze, so two consecutive milestones read identically:

```
           · 0:23   candor-scan              30 crates
           · 0:33   candor-scan              30 crates
```

The per-crate clock is the one number still moving, so after 8 seconds on the same crate the line says
so: `30 crates · 17s on this one`. That is the true reason it is quiet — this crate is big — rather
than a reassurance that it is still alive.

**A real report: no animation at all, and a 50-second void.** The paste that came back had neither the
spinner nor the cargo log — which is the tell. Had stdout not been a terminal, all 48 `Compiling` lines
would have been there; they were not, so the TTY branch DID run and the terminal simply never renders
in-place carriage returns while a command is in flight. Warp and other block-rendering terminals behave
exactly this way. **An animation nobody can see is not a progress indicator**, so it is now the bonus
rather than the mechanism.

The floor is a PERSISTENT line — first at 3 seconds, then every 10 — which survives in scrollback and in
a pasted transcript:

```
           · 0:03   resolving dependencies
           · 0:13   syn                        3 crates
           · 0:23   memchr                     5 crates
           · 0:43   candor-scan                9 crates
         ✔ candor-scan 0.38.1 · candor-query 0.38.1
           built 9 crates in 0:45
```

The first one at 3s is the one that matters: it turns *"has this hung?"* into *"it is working"* before
anyone reaches for ctrl-C.

**Colour, gated so it cannot break anything.** `bin/candor` had none. It is now applied to the engine
table (dim labels, bold versions), `✔`, `⚠ SHADOWED`, `✘ SPEC DRIFT`, `MISSING`, the drift warning and
the progress line — and **only when stdout is a terminal**, with `NO_COLOR` and `TERM=dumb` honoured. Every
captured run — `candor.test.sh`, CI, `$(candor …)`, anything piped — gets plain bytes, so the greps that
read this output keep working. Verified: zero escape sequences in captured output, dispatcher contract
still green.

**And the line now says something worth reading.** Flashing cargo's raw last line was just a quieter
wall — *"Locking 35 packages"*, *"Downloaded candor-scan v0.38.1"* — none of which a person can act on.
It now shows the crate being compiled and a climbing tally:

```
           ⠦  0:05   candor-classify                          10 crates
           ⠧  0:06   candor-scan                              11 crates
```

and finishes by naming what the wait bought, rather than a bare tick:

```
         ✔ candor-scan 0.38.1 (spec 0.38) · candor-query 0.38.1 (spec 0.38)
           built 31 crates in 1:44
```

**No progress bar, deliberately.** cargo never says how many crates it will compile — `Locking N
packages` is the dependency graph, not the build list, and several are already cached. A bar filling
against a number this tool invented would be exactly the over-claim candor exists to refuse, committed
in candor's own installer. A climbing count is true, and it moves.

One bug found on the way and worth remembering: **`grep -c` PRINTS the count and still exits 1 when it
is zero**, so a `|| echo 0` fallback appends a second line and `[ "$n" -gt 0 ]` gets `0\n0` —
*"integer expression expected"*.

Letting cargo speak fixed the hang and created a wall: ~90 lines of build transcript in the user's
terminal. On a TTY the rust build is now **one self-erasing line** — spinner, elapsed clock, and the
build's current action, truncated to the terminal width — which flashes each line as it arrives and
leaves nothing behind but the ✔.

**The clock is ours, not the output's, and that is the whole design.** The stretch that looks hung is
the one where cargo says nothing for a minute inside a single crate; a spinner driven by arriving lines
freezes exactly then. The first attempt ticked on a `read -t 1` timeout — and **bash 3.2, which is what
macOS ships and what this script runs under, returns 1 from `read -t` on timeout, indistinguishable from
EOF**, so the loop exited at the first quiet second. Measured: a 6-second silent build produced ONE
tick. The build now runs in the background while this loop polls, so the tick rate is independent of the
build's chattiness and of the bash version — same test now shows six.

Two things it deliberately does not do. **Redirected output is untouched** — `candor update | tee`, CI,
and the autofetch path that writes to stderr all still get every line, because carriage returns are
garbage there and the full log is what debugs a failed build. And **a failure prints the tail even on
the TTY path**: a self-erasing view that erased the error too would be the worst of both.

Exit status is read per branch — `PIPESTATUS[0]` for the redirected pipeline, the return value for the
TTY function. Reading `PIPESTATUS` after the `if` would have read the `[ -t 1 ]` test and called every
build a success.

## 2026-09-15 — 0.38.1: the front door, after using it (released 2026-09-15 as 0.38.1)

**The hazard note broke the pin it was warning about.** Written as a trailing comment on the
`ENGINE_PIN_RUST` line, it made `release.sh` step 7 report *"rust is pinned to 0.38.0"* about a file that
said `0.38.1` — because `_release_set.sh` reads these with a sed anchored immediately after the closing
quote. The dispatcher's own shell assignment read `0.38.1` fine, so **two readers of one value
disagreed and the release tooling took the wrong half**. Fixed both ends: the note moved above the line,
and the reader now tolerates a trailing comment — a widening in the safe direction, since failing to see
a pin that IS set ships the wrong engine under a newer umbrella, while seeing one cannot. Calibrated on
six shapes, including the two that must stay invisible (a commented-out pin, and the resolution line
that references the variable).

**The scoped pin turned three dispatcher-contract rows red — for being right — and the repair is the
interesting part.** `bin/candor.test.sh` asserted that rust sits on the FAMILY line, which is true only
while the shipped file leaves `ENGINE_PIN_RUST` empty. The file itself already records this happening
once, for java at 0.35.1: *"they used to run with no override at all, which silently depended on every
`ENGINE_PIN_<E>` in the shipped file being empty."* Rust is the second case.

The two `doctor`/`engines` controls now construct the undiverged state across **all four** engines rather
than one. And the row about java not moving rust asserts the INVARIANT instead of a literal: it resolves
rust with and without a java pin and requires the two to be identical. **The first repair was worse than
the defect** — pinning rust at the family line inside the row made it pass by asserting what the *next*
row already tests, so the leak it exists to catch would have gone untested. A test edited to unblock a
release. The invariant form needs no literal and survives any future scoped patch; calibrated by
injecting a real java→rust leak, which reddens it.

**Pin moved after the engine published:** `ENGINE_PIN_RUST="0.38.1"` in `bin/candor`, with `ENGINE_PIN`
left on the family line (`0.38.0`) because java/ts/swift/agents were not part of this cut. The hazard
note sits beside the line itself, not only here — see the warning above about clearing it.

A SCOPED patch — `candor-rust` and the umbrella only. The spec floor does not move (`git diff
v0.38..HEAD -- SPEC.md` is empty), and java/ts/swift/agents are not republished because nothing in them
changed. What this ships is everything below, and all of it came from **running the install path as a
user rather than from a suite**: every gate stayed green throughout.

- `candor update` showed no progress for minutes and read as a hang; it also claimed ✔ for an engine
  that a stale copy earlier on PATH would shadow — reported from a real machine as `✔ candor-swift
  0.37.0` printed four lines above `candor-swift 0.27.0` in the same run's own table.
- `candor scan` self-heals a missing JVM engine, so all four arms now behave the same way.
- A failed fetch names a remedy that can actually work, instead of the command that had just skipped.
- `candor doctor`'s drift warning printed its own evidence as a contradiction (identical dates).
- **candor-rust ships release binaries for the first time**, so the Rust engine no longer needs a
  compiler. It was the only engine in the family that did.

**`ENGINE_PIN_RUST` IS SET FOR THIS CUT, AND IT MUST BE CLEARED AT THE NEXT FAMILY ONE.** A scoped patch
moves one engine, so `ENGINE_PIN` stays `0.38.0` and `ENGINE_PIN_RUST="0.38.1"` overrides it — which is
exactly what the per-engine pins are for. But a NON-EMPTY override silently beats `ENGINE_PIN`, and a
stale `ENGINE_PIN_JAVA` doing precisely that nearly shipped java 0.36.2 behind a 0.37.0 front door at the
⟨0.37⟩ cut. The note lives beside the line in `bin/candor` too.

## 2026-09-15 — review pass: three defects in last night's own changes

- **`candor doctor`'s drift warning printed its own evidence as a contradiction.** A build trailing its
  sources by minutes on the same day showed *"installed build is OLDER than candor-rust's sources
  (2026-09-14 vs 2026-09-14)"*. The comparison is on epoch seconds and was right all along — the display
  was date-only. A true warning whose evidence reads as self-refuting is worse than a silent check,
  because it teaches the reader to disbelieve a correct message. Now prints date **and time**.

- **`jvm_rc` was being set by the rust and swift arms.** It is `candor update`'s overall exit status, not
  the JVM's. Renamed `update_rc`. The behaviour was right; the name sent a reader debugging a swift
  shadow into JVM code.

- **The rust arm verified `candor-scan` but not `candor-query`.** A shadowed query would have shipped
  unreported — the same asymmetry `ci/verify-binary.sh` refuses, and the one that started this whole
  thread. Both are checked now.

Verified against the **real** `candor update`, reproducing buffy's exact shape (a 0.27.0 `candor-swift`
earlier on PATH than `~/.candor/bin`): the ✔ reports the true 0.27.0 rather than the downloaded version,
names both paths, and the command exits 1.

## 2026-09-14 (later still) — `candor update rust` prefers a prebuilt binary

candor-rust now publishes `candor-scan-<plat>` / `candor-query-<plat>` for `macos-arm64` and
`linux-x64`, so the Rust arm fetches a binary in seconds instead of building from source for minutes —
and, more to the point, **without a Rust toolchain at all**. It was the only engine in the family that
required one; candor-java and candor-swift have shipped native binaries for releases.

The curl simply 404s for a pin older than ⟨0.38⟩ and falls through to cargo, so no version test is
needed, and cargo remains the path for platforms with no published binary. The downloaded binaries are
**run before being installed** — `curl -f` only says the bytes arrived, and a truncated or wrong-arch
file arrives with a 200 and then fails to exec, which would take the Rust engine down for every later
command rather than just this one. That is the guard the JVM arm already applied to its native binary.

Verified against the current state, where v0.38.0 has no assets yet: the fetch fails, and `update` falls
back to cargo without breaking.

## 2026-09-14 (later still) — `candor scan` self-heals a missing JVM engine

Two follow-ons, both found by running the three-line install block from a machine with nothing on it.

**`candor update` is out of the install copy.** Now that every scan arm self-heals, `candor scan .`
fetches the one engine that repo needs. `candor update` is the existing-user command — it syncs the whole
family to a new pin after `brew upgrade candor`. In the install block it made a first-time reader
download three engines to fix a problem they did not have.

**The failed-fetch message named a remedy that could not work.** `candor update <lang>` SKIPS rather than
fails when the prerequisite is missing — no cargo ⇒ "skipped (no Rust toolchain)" — so a scan that then
said *"could not be fetched — run `candor update rust`"* sent the user round a loop whose second lap
prints the same skip. Measured end to end: announce a fetch, skip it, then advise the command that just
skipped. It now says **"install a Rust toolchain first (https://rustup.rs), then re-run"** when cargo is
absent, and keeps the update command when cargo is present; swift names its macOS-arm64 constraint the
same way. A failure has to carry a remedy that can actually work.

**Worth knowing, not fixed here:** candor-java and candor-swift ship native binaries — *no JVM required*,
*no Swift toolchain required* — while **candor-rust publishes no release assets at all**, so the Rust
engine is the only one that needs a compiler on the user's machine. That is the reverse of what a reader
would guess, and it is why the rust arm is the one that can dead-end.

**And the progress fix would have regressed the moment anyone piped it.** `sed` line-buffers on a tty and
BLOCK-buffers into a pipe, so `candor update | tee build.log` — and the autofetch path, which sends this
to stderr — would have gone silent again and dumped at the end. Replaced with a `read` loop, which emits
per line whatever stdout is. Verified through a pipe: one line per second, not four at the end.


Three of the four scan arms already fetched a missing engine; the JVM arm fell through to `run_java`,
whose last tier dies with *"run `candor update` to fetch it"*. So a first-time Rust user pasting
`candor scan .` just worked, and a first-time JVM user pasting the identical line got an instruction
instead of a scan. **Three arms self-healing and one not is worse than none self-healing** — nothing in
the output tells the reader which language they happen to be in, so the behaviour looks arbitrary.

The java arm now calls the same `autofetch_engine` the rust and swift arms use: it announces what it is
fetching and from where, fetches, and goes on to scan. With `CANDOR_NO_AUTOFETCH=1` it exits 2 naming
the remedy, rather than crashing — verified both ways, including that the healed run then produces a
report rather than merely installing something.

**Put on the scan path, not inside `run_java`**, because `engine_release` calls `run_java --version` to
PROBE which engine is installed, and a probe that installs is not a probe.

A comment on `ensure_engine` still read *"scan never does this"*. That stopped being true for rust and
swift some time ago and is now false for java too; corrected rather than left as a description of a
policy the code had already abandoned.

## 2026-09-14 (later) — `candor update`: it looked hung, and it lied about the engine it installed

Three defects, all in the first thing a new user runs after installing.

**It printed nothing for minutes and read as a hang.** The rust engine builds from source, and the call
was `cargo install -q … 2>/dev/null` — quiet *and* stderr discarded, so cargo's own `Compiling …` lines,
which are the progress indicator, were thrown away. They now come through, indented under that engine's
row, behind a line that says the build takes a few minutes.

Fixing that introduced a worse bug for one commit: `if cargo … | sed …; then` tests the LAST command in
the pipeline, so a FAILED build behind a successful `sed` would have printed ✔. Read `PIPESTATUS[0]`.
That is this tool's own cardinal sin — a green verdict over an unchecked artifact — in its installer.

**The ✔ verified the file it had just written, not the engine that will run.** `rust_bin` searches PATH
*first* and only then `~/.candor/bin`, so an engine left on PATH by an older install shadows everything
`candor update` fetches — and the update said ✔ regardless. Reported from a real machine: `✔ candor-swift
0.37.0` printed four lines above `candor-swift 0.27.0 (spec 0.27)` in the same run's own summary table.
The download was correct; the engine that actually runs was from 2026-08-04. The ✔ now resolves the
engine the way every later command will, and when the two differ it names both paths and the fix, and
`update` exits non-zero — a shadowed install is not a successful one.

**Long lines wrapped badly even on a wide terminal.** The registries banner, the SPEC DRIFT line and the
checkout-drift note are wrapped by hand at ~76 columns. These are read in a terminal; a sentence that
soft-wraps at whatever width the window happens to be reads as damage, not prose.

## 2026-09-14 — family build bump (released 2026-09-14 as 0.38.0)

**Pins moved to 0.38.0 after the engines published**, which is the order that makes them meaningful:
`bin/candor` `ENGINE_PIN`, `adopt/candor.yml` (`CANDOR_JAVA_VERSION`), `adopt/candor-digest.yml`
(`candor-agents@v0.38.0`), the VS Code extension's `version` **and** `candorTsVersion` (they must track
each other at major.minor — enforced by `integrations/vscode/test-vscode.sh` gate 4, not by preflight),
and JetBrains' `candorTsVersion` + `candorJavaVersion`. Each was RESOLVED before being written, not
string-matched: crates ×4 at 0.38.0, `candor-ts@0.38.0` on npm, six GitHub releases all non-draft, and
the jar the jbang and adopt pins name returning HTTP 200 at 1,243,992 bytes — byte-identical to the
locally built artifact. That is the 0.24 lesson: a pin naming a URL is not the URL existing.

`assert-audit`'s structural arm no longer counts a **version constant** as an effect-classification
rule. It reddened candor-ts's `main` at the ⟨0.38⟩ bump, after the release was staged, on the single
line every floor bump edits in every rule file: `const SPEC_VERSION = "0.38"`. By the arm's own words a
rule change *"IS an assertion about what candor believes an effect to be"* — a version constant asserts
nothing of the kind. Which contract a build speaks is gated elsewhere and harder: preflight [1], [2] and
[4], plus the four-way suite.

**The sharp half is why it looked untested.** No test FILE changed in that range — because candor-ts's
doc-drift gate reads the floor straight out of `scan.mjs` and asserts every doc agrees with it, and a
DERIVED assertion does not change when the value it derives from does. candor-swift passed the identical
bump only because its floor pin is a literal, so the bump had to edit a test. The gate was rewarding a
literal pin over a derived one — the opposite of what this repo asks for, and the exact thing candor-ts's
own comment warns about: *"a literal in a drift gate pins the drift it exists to catch."*

Narrowed per LINE, with both directions in the selftest (now 11 cases): a version constant alone is
excused; a real rule riding on the same line, or added in the same commit, still fails.

`release-preflight [2]` — the bump-miss check — now ignores a stale `spec` inside a **committed report
document**, and only there. A report records a scan that happened; its `spec` is a record, not a
declaration of what this build speaks, and editing it would replace a true record with a false one.
The check already encoded that idea twice (it excludes `.candor/` wholesale, and exempts a line that
BUILDS an envelope) and missed the case of a report committed outside `.candor/` —
`candor-rust/sample/`, a sample output the README points readers at, which nothing in code reads and
so nothing was ever going to update.

**The first draft of the filter was wrong in the dangerous direction and a calibration case caught it.**
It grepped the first three lines for `"candor":` and silenced `candor-java/jbang-catalog.json`, whose
line 3 is an ALIAS named `candor` — a packaging pin, the exact class [2] exists to catch, and the exact
file whose stale URL 404'd for every jbang user at 0.24. It now PARSES: a file qualifies only if its
top-level `candor` key is an object carrying `spec`. Unparseable or unreadable JSON stays loud — a file
the filter cannot classify is not one it may excuse. Five calibration cases, and the one that mattered
was written to test the LOUD direction rather than the quiet one.

No change to the umbrella's shipped surface — `adopt/`, `integrations/` and `fingerprint/` are as they
were. `ENGINE_PIN` moves to 0.38.0 so `candor update` and the Homebrew formula fetch the engines this
cut published, and `UMBRELLA_VERSION` moves with it.

What did move here is the family record, because ⟨0.38⟩ closed its own gap late: `BACKLOG.md` §6c now
states that PART 89 is green on all nine arms in both engines with an EMPTY xfail list (R438 rust, R429
swift and R287 all closed), and names the three rows that opened while closing it — **R439** (candor-ts
condition maps, a live ⟨0.21⟩ break that should land before anyone says ⟨0.38⟩ closes the
conditional-arm family), **R440** (a pre-existing rust silence, found by an instrument added to
disprove it and measured at 960 occurrences over 1,556 crates, 53 undisclosed), and the fact that the
swift fix's A/B measured **REACH 0** over 878 real Swift files — so its blast radius is bounded by a
gate and a fixture rather than measured on code carrying the shape.

## 2026-09-14 (later) — the review of those fixes found a THIRD lie, and it was mine

- **R437 — the R408 fix turned a caught stale build-constant into a GREEN.** `pin_version` returned an
  empty string both when a key was ABSENT and when it REFUSED, and `grabver` treats empty as "nothing
  here". So a refusing repo dropped silently out of the build-version set and preflight printed
  **"✔ all self-declared build versions agree"** over a repo it had never read — where the pre-R408
  `head -1` had answered with a hard `✘`. A false GREEN in the gate that authorises the release,
  introduced by the fix for a false green one check over. The two outcomes are now separated by EXIT
  CODE (refused = 2, absent = 1), where a caller cannot spend the distinction by accident, and `grabver`
  reports a refusal as a finding.
- **`CI_WATCH_FAULT` leaked into the R403 selftest subshells**, so an exported fault variable — which
  this file's own re-verification recipe tells you to set — took umbrella gate 14 red for nothing
  (`--selftest` exit 3). Cleared in the case subshells; the live fault path still reddens.
- **The comparison arm gained the case 8 mutations proved was missing**: the `seen_wf` dedup was
  asserted by nothing, because every case fed a single row. Two rows for one workflow, newest first.

## 2026-09-14 — two release instruments that were lying, both caught by their own fault hooks

- **`gate-run.sh` — a missing GraalVM made candor-java's whole gate list read NOT GREEN** with no defect
  in the repo (SOUNDNESS R427). `./gradlew nativeCompile` is a path the repo owns, so the pre-run skip
  check runs it, and it then fails inside on the absent toolchain: nine gates green, one red, verdict
  NOT GREEN. This is the sibling of the `${{ }}` arm that file already carries, which exists because an
  unexpandable GitHub expression "made candor-java permanently red for a reason that is not a defect in
  candor-java" — a missing toolchain is the same thing by another spelling, and only one of the two was
  handled. Matched on the TOOL'S OWN sentence, never on the exit code; calibrated both ways so a genuine
  `nativeCompile` failure still FAILs; counted as UNRUN, so the verdict stays INCOMPLETE rather than green.
- **`ci-watch.sh` — the earlier-commit red guard was CORRECT and UNREACHABLE** (SOUNDNESS R428). The
  branch that prints "no run expected" ends in `continue`, so the check written for exactly that case
  sat below it and never ran — a failure on commit N stayed invisible the moment a docs-only commit N+1
  landed whose paths trigger nothing. **Found by the tool's own `CI_WATCH_FAULT=stale-red`**, which
  recolours every completed non-HEAD run as a failure and still produced `ci-watch: OK`. A guard that
  cannot be made to fire is not a guard, and this is the first time a fault hook here has caught its own
  arm being unreachable rather than wrong. The re-verification recipe is now in the function header,
  because it needs the live API and cannot live in `--selftest`.

## 2026-09-13 — the tooling a code review found wanting (released 2026-09-13 as 0.37.0)

- **Front-door pins moved to 0.37.0** — `ENGINE_PIN`, the `adopt/` java + agents pins, and the VS Code /
  JetBrains `candorTsVersion` / `candorJavaVersion`. Moved AFTER the engines published, because a pin
  naming a tag that does not exist yet points at a 404 — the 0.24 failure where preflight passed green on
  a `jbang-catalog.json` that said the right version while the download returned 404.
- **The VS Code extension's own version tracks the server pin**, 0.36.2 → 0.37.0. Its gate 4 requires
  `version` to track `candorTsVersion` at major.minor, and I had moved the pin while leaving the version —
  caught by the extension's OWN CI, not by preflight, which does not know that rule. JetBrains'
  `pluginVersion` is a genuinely independent axis and is untouched.
- **`ENGINE_PIN_JAVA` cleared.** It still read `"0.36.2"` from the java-only patch line, and a NON-EMPTY
  per-engine override silently WINS over `ENGINE_PIN` — the fallback fires only when it is empty. Left
  set, `candor update` would have installed candor-java 0.36.2 against a 0.37.0 front door while every
  other engine moved, and nothing would have said so.

- **`workflow-check.sh`** — NEW. Catches workflow files that are valid YAML and invalid GitHub Actions.
  Written because an empty GitHub expression inside a shell COMMENT made four engines' `ci.yml`
  unparseable: no jobs ran and the failure reported against the file PATH rather than the workflow name.
  `yaml.safe_load` passes on such a file — two validators disagree and only one runs locally. A review
  then found the first cut red two VALID workflows (a `fromJSON` matrix, a folded scalar) in a BLOCKING
  gate, aggregated zero files to OK, claimed in its own header to catch a shape it does not, and — worst
  — could not see any of the four engine workflows it was written for, because it ran umbrella-only and
  `shell-lint`'s `paths:` filter excluded workflow edits. All four fixed.
- **`assert-audit.sh`** — a docs-only range now SELF-SKIPS (exit 3, visibly unjudged) instead of failing,
  after triaging 120 commits: 4 imprecision, 9 real, and four of the nine flagged the masking-guard
  commits whose *"never a broken gate"* sentence R399 later disproved. Now a CI gate in all four engines.
  Its header records that QUOTING a false assertion trips the detector — it failed its own introducing
  commit in four repos.
- **`ci-watch.sh`** consults `RS_FAMILY` instead of restating the seven repo names with java and ts
  swapped, and refuses rather than falling back to a hardcoded list.
- **`spec-bump.sh`** calls `reanchor_banner.py` instead of printing a note for a human to act on — the
  Contents banner needed the same hand re-anchor at three consecutive floor bumps, guarded only by a
  printed line someone had to read.
- **BACKLOG** — items 3, 4 and 5 closed, each recording what was MEASURED rather than what was planned.
  All three were right about the vein and wrong about the remedy.

## 2026-09-12 — preflight [9] could only be satisfied by a lie (released 2026-09-12 as 0.36.2)

- **Checks [5b] and [9] contradicted each other once a repo was tagged mid-cut — SOUNDNESS R413.** The
  family cuts in two stages: engines first, then the umbrella once the pins move. On 0.36.2 candor-ts was
  tagged and published, then took two more commits while the umbrella half was still in flight — and
  could then satisfy neither gate. [5b] demands the changelog describe what the repo ships; [9] demands
  `## Unreleased` be empty when cutting. Populating the section breaks [9]; emptying it breaks [5b].

  **[9]'s printed remedy was the dangerous half:** *"rename it to `## [0.36.2]`"* would have filed
  post-tag commits under a released version's heading — a false claim in a published changelog, which is
  the one outcome neither gate should be able to force.

  [9] now skips a repo whose `v<version>` tag already exists: such a repo has shipped, so its
  `## Unreleased` is next-version staging rather than content stranded by this cut. It asks the same
  question `release.sh`'s own skip branch asks. A repo not yet tagged is unaffected. Note [9] had already
  scoped itself to *"THE CUT SET, not the family"* and was still one distinction short — being **in** the
  cut set and having **already been cut** are different states, and a two-stage release reaches it.

## 2026-09-12 — the front door moves to 0.36.2 (released 2026-09-12 as 0.36.2)

- **Cross-repo pins → 0.36.2**: `ENGINE_PIN`, `ENGINE_PIN_JAVA`, both `adopt/` workflow pins,
  candor-java's jbang catalog, and the VS Code / JetBrains client versions. Bumped in a SECOND commit
  after the engine releases exist, because each names a published artifact and 0.24 shipped a jbang pin
  to a tag that was never cut. `ENGINE_PIN_JAVA` is named explicitly because it defaults to `ENGINE_PIN`
  only when EMPTY — a stale non-empty value silently outranks the family line and `candor update` keeps
  installing the old engine.

## 2026-09-12 — the release instruments gate themselves (released 2026-09-12 as 0.36.2)

- **`ci-watch.sh`'s HEAD-scoped `gh run list` had no `--limit` — SOUNDNESS R402.** It pages at 20, and
  that one page is shared by every workflow in the repo, so a crowded commit could push a REQUIRED
  workflow off it (a false `REQUIRED BUT ABSENT` over a workflow that ran) or a non-required one (no row
  at all, which the earlier-commit net cannot rescue because it skips the sha as "already judged"). The
  remedy was written down in `BACKLOG.md` and applied to `release-preflight.sh`'s two call sites in the
  same change, and missed here. Latent — the busiest sha carries 6 rows against 20.

- **`ci-watch.sh --selftest` was run by NOTHING — SOUNDNESS R403.** No workflow, no `verify-local.sh`, no
  gate line, while R382 and R384 both landed in that file. It is now a one-line step in
  `release-scripts.yml` (one line deliberately, so `gates.sh` lists it as runnable rather than as an
  un-run block line — R406's lesson). It needs no network: it stubs `gh` as a shell function.

- **The `drop-row` fault hook promised an arm it could not always reach — SOUNDNESS R404.** On a
  single-workflow repo, dropping the first row emptied the set and took the NO-RUN-AT-HEAD arm instead,
  so the hook looked installed and proved nothing. It now refuses loudly when fewer than two rows exist.
  Measured both ways: candor-agents refuses and stays OK; candor-rust fires `REQUIRED BUT ABSENT` and
  goes red.

- **`gate-run.sh --dry-run` always exited 0 and printed no verdict — SOUNDNESS R407.** The `exit 0` sat
  above the verdict block, so a preview answered green where the real run answered 2. A dry run cannot
  know whether a gate would PASS and makes no claim about it, but it knows exactly what it could not RUN.
  candor-spec's preview now answers 2 and says "nothing was executed, so this is NOT a verdict".

## 2026-09-11 — candor-spec's gate list could only ever answer zero (released 2026-09-12 as 0.36.2)

- **`gate-run.sh` replayed CI's `working-directory:` as a `cd <repo> &&` prefix from INSIDE that repo —
  SOUNDNESS R389.** CI checks each repo out at `$GITHUB_WORKSPACE/<repo>`, so a step's working directory
  names the repo itself; `gates.sh` renders that faithfully and `gate-run.sh` had already `cd`'d to the
  repo root, so every such gate died on `cd: candor-spec: No such file or directory`. Found during the
  0.36.1 cut: that repo reported **0 ok / 4 FAILED** while all three runnable gates pass when invoked the
  way they actually execute. A list that cannot return anything but zero is worse than a broken gate — the
  per-repo rule exists because candor-swift's `main` sat red for four commits unnoticed. The strip takes
  the repo segment and keeps any remainder (`cd <repo>/sub` → `cd sub`); a real subdirectory (`cd lean &&
  bash check.sh`) survives untouched, which is the control.

- **`candor-spec/lean/check.sh` exited 2 when the lean toolchain is absent**, so an unrunnable gate read as
  a failing one — the third spelling of the class the `${{ }}` and python/python3 arms already handle. It
  now exits 3, the self-skip convention `gate-run.sh` states and candor-rust's strace gates adopted, so
  the verdict is INCOMPLETE rather than green or red.

- **Two defects in this fix were caught by its own fixture, not by re-reading it.** The first cut handled
  only the exact-root shape and left `working-directory: <repo>/<subdir>` still double-cd'ing. Then
  calibrating the fixture against a deliberately un-fixed tool condemned one of its own three assertions
  as vacuous: it grepped for `No such file or directory`, which occurs 0 times in the captured output
  either way, because the gate's stderr goes to a per-gate log file.

## 2026-09-11 — the release-authorising instrument stops lying (released 2026-09-11 as 0.36.1)

- **The front door's pins move to 0.36.1 — `ENGINE_PIN`, `ENGINE_PIN_JAVA`, the two `adopt/` workflow
  pins, candor-java's jbang catalog, and the VS Code / JetBrains client versions.** The pins are bumped
  in a SECOND commit, after the engine releases exist, because each one names a published artifact and
  0.24 shipped a jbang pin to a release that was never cut. `ENGINE_PIN_JAVA` is called out by name here
  because it is the one a previous cut left behind: it defaults to `ENGINE_PIN` only when empty, so a
  non-empty stale value silently outranks the family line and `candor update` keeps installing the old
  engine. The VS Code extension's own version moves with them, per the convention its own commit
  ("the VS Code extension version tracks the server pin") set.

- **`ci-watch` reported REQUIRED BUT ABSENT over a workflow that ran and succeeded — SOUNDNESS R382.**
  A run whose workflow id the map could not resolve fell back to the bare numeric id, which is not a
  file, so the file comparison missed and manufactured a false alarm — while the same run printed
  `✔ success` two lines above. A false ABSENT is indistinguishable from a real one, which is how the
  arm that catches a genuinely unrun gate gets discounted by whoever reads it. An unresolvable id is
  now a named red row and the required-workflow check is skipped for that repo, exactly as it already
  is when the whole map fails. `CI_WATCH_FAULT=drop-map-entry` makes the arm reachable on demand.

- **`ci-watch --wait` called a healthy push NO RUN AT HEAD — SOUNDNESS R384.** Its "GitHub has not
  created the run yet" window measured COMMIT age, and this project's own rule is commit → run that
  repo's gate list → push. `gate-run.sh` takes minutes, so the commit was always past the window by
  the time the push landed: 421s commit age against an 81s-old push. It now uses the upstream ref's
  mtime, which the push itself writes, and falls back to commit age when the ref is packed.

- **`release-test.sh`'s two `grep -qv` controls were vacuous — SOUNDNESS R364.** They passed over the
  very output they existed to forbid. (Entry added late: this landed after the 0.36.0 tag, so the
  published v0.36.0 notes do not carry it.)

## 2026-09-09 — three defects in the RELEASE MACHINERY, `assert-audit.sh` stopped relying on prose, and the corpus harnesses moved off `$TMPDIR` (released 2026-09-09 as 0.36.0)

**Two vacuous controls in `release-test.sh` — SOUNDNESS R364.** `grep -qv PATTERN` is not "the output
lacks PATTERN": it succeeds whenever any LINE lacks it, so a control asserting the stager "stays quiet"
passed over an output whose first line was the warning. Both sites now use `grep -q` negated in the
shell. The `WARN candor` control has been falsified — forcing the stager to warn now fails it, which it
never could before. Worth knowing for anyone re-checking: this machine's `grep` is a ugrep shim that
returns 1 for the same `-qv` input and makes the old form look sound; the defect is only visible through
`/usr/bin/grep`.

**The VS Code extension's own version tracks the server pin**, which is a coupling I did not know about
until its CI failed on the pin commit: `test-vscode.sh` gate 4 requires `mm(package.json version) ==
mm(candorTsVersion)`, so bumping the pin to 0.36.0 and leaving the extension at 0.35.0 is drift. I had
seen that `"version": "0.35.0"` while bumping the pins and reasoned it was a separate axis published
separately via `vsce`. It is a separate axis — and the gate couples their major.minor deliberately, so
an installed extension cannot silently pair with a server line it was never tested against. JetBrains
has no such coupling (`pluginVersion` is on its own scheme), which is why only this one failed.

**Cross-repo pins moved to 0.36.0** — `bin/candor`'s `ENGINE_PIN` and `ENGINE_PIN_JAVA`, the `adopt/`
java and agents pins, and the VS Code / JetBrains `candorTsVersion` and `candorJavaVersion`. These move
AFTER the engines are published, which is why they are a second commit: the umbrella tarball carries the
front door's pins and Homebrew hashes that tarball, so cutting the umbrella first would ship a 0.36.0
front door that installs 0.35 engines — the failure `release.sh` step 7 refuses to let happen.
`ENGINE_PIN_JAVA` moves to 0.36.0 rather than staying at 0.35.1 because candor-java is IN this cut: as
the reference engine it must declare the new floor first, even though its only source change is the
`SPEC_VERSION` constant.

**AND THE FIRST REAL RUN OF `release-preflight.sh` FOUND A THIRD — SOUNDNESS R368.** Both spec-leftover
scans read the working tree, so on this cut they reported 56 stray `spec 0.35` strings; every one is a
`candor-rust/soundness/realworld/**/r.*.json` written by a local oracle run and gitignored, while ZERO
tracked files anywhere still said it. The checks' own message is "in shipped source/docs/packaging", and
an untracked artifact is none of those. Left alone it reds every release for a person to wave through,
and a real leftover would then be one line among dozens of known-benign ones — the burying the scan's own
comment says it splits fixtures out to avoid. Both scans now filter through `git ls-files`.
(The code for this landed in the preceding commit, whose message describes only the changelog edit it was
swept in with — recorded here so the change is not invisible.)

With that filter in place ONE leftover survived — and it was the one the 56 artifacts had been burying,
which is the argument for the filter in a single line. It is `SOUNDNESS.md:590`, a row quoting measured
evidence (`candor-scan 0.35.0 (spec 0.35)`): a permanent historical fact in a register, not a stale
declaration in shipped source. The scan already excludes `CHANGELOG*`, `BACKLOG.md` and `*-LOG.md` for
that reason, and `*-LOG.md` catches `SOUNDNESS-LOG.md` while missing `SOUNDNESS.md` — the same kind of
document, and much the largest. Now excluded from both scans.

**AND A FOURTH PASS FOUND TWO FALSE SENTENCES IN THIS FILE'S OWN TOOLING — SOUNDNESS R365/R366.**
`_ci_verdict.py` still carried the pre-R352 rule — "a `success` wins the group outright, wherever gh
lists it" — presented as THE FIX, forty lines above the paragraph that calls it the defect. It arrived
with the commit R352 later diagnosed, and R352, R356 AND R360 each edited that file without removing
it, so a reader going top-down learned the defect as the current design. It is replaced with the rule
as it actually stands. A second comment there claimed R360's change was "only about which entry
represents the group"; measured, it moves the VERDICT in three arrangements of four, always in the
false-RED direction. And `find_version_heading` claimed to be "kept BYTE-IDENTICAL" to the question the
publisher asks — the same sentence R361 retracted a few lines above, left standing in the function that
runs on all six engine repos rather than on the umbrella alone. Seven of twelve probe headings
disagreed, in both directions; it is now a prefix test in the publisher's order, and all eight agree.

**AND A THIRD PASS FOUND THE SAME CLASS AGAIN — SOUNDNESS R360/R361.** R356 closed the same-second
TIE door in release gate [10] and left the RECENCY door open: a `skipped` run newer than a failure at
the same sha won its group and answered OK, where a `cancelled` in the same position correctly answered
BAD. Both twins mean no judgement was reached, so both now lose to a sibling that reached one. The
acceptable-conclusion set is defined once and read by both the tie test and the verdict — R356 said it
had done that and had not, leaving two copies of the predicate, which is the drift that produced R356.
And R357's two branches spelled their rule two different ways, neither of them the question
`_release_notes.sh` actually asks (`sect_newest`: the first `## ` heading that is not `## Unreleased`,
any shape), so a heading without an em dash still produced the false-OK-then-rc=3 sequence R354 was
written to close. Both branches now call one helper mirroring the publisher.

**Neither R356 nor R354 was pinned by any test** — a mutation showed 0 of 13 gate-[10] fixtures and 0
of 3 stager fixtures changed verdict across those commits, the same condition under which the original
defects shipped green. Five fixtures added and mutation-verified.

**AND MY FIXES FOR TWO OF THEM HAD THE SAME DEFECTS — SOUNDNESS R356/R357.** A review dispatched
because two of the day's cardinal sins came from the previous day's fixes found that the pattern held
here too. R352's tie rule asked `!= "success"` while the verdict treats both `success` and `skipped`
as acceptable, so a `skipped` twinned with a failure at the same second answered OK — a masked failure
in release gate [10], the class R352 was written to close, in the same gate, and order-dependent
besides. A null `workflowDatabaseId` also merged every workflow into one group, because
`.get(k, default)` does not fall back on a present-but-null value. And R354's postcondition lived only
in one branch: the sibling `SAME` route searched the whole file for a stamp, so a re-run found the
stamp run 1 had written on an OLDER section, announced the newest was already stamped — false — and
let staging proceed into the [9b] refusal R354 exists to prevent.

**A failing CI run read as OK in RELEASE GATE [10] — SOUNDNESS R352.** `_ci_verdict.py` let any `success` win its workflow group, so a newer FAILURE at the same sha was masked. Measured on identical
stdin and argv: the published v0.35.0 answered `BAD ci:failure`; this answered `OK`. Gate [10] is the
check that authorises publishing a commit. The trigger is documented rather than hypothetical —
`native.yml` and candor-swift's `release.yml` both carry `workflow_dispatch` RECOVERY paths that create
a second run at an unmoved sha, and the cron oracles re-run at a sha that has not moved. The rule is now:
a `cancelled` entry loses to a non-cancelled sibling; the newest wins; and a same-SECOND tie goes to the
FAILURE, because whole-second granularity is exactly where "newest" stops being decidable — which is the
defect this file was originally written for. "Worst wins" was tried first and is wrong: it blocks every
legitimate re-run at an unmoved sha. **`release-test.sh` was green over this because the same commit
that introduced it INVERTED the assertion that pinned it** — tie1's message went from "the failure must
be reported" to "the superseded failure does not leak through", and nothing in that fixture
distinguishes superseded from genuinely-latest: both entries carry the same whole second. Both tie
assertions are now RED in both listed orders, with `idsame` as the control that keeps a genuine
supersede green.

**`rs_pin_violations` asked a string comparison and reported an existence claim — SOUNDNESS R353.** Its
not-in-cut arm flags a pin equal to the version being cut, and prints "that names a release nobody
published" — which the test cannot know. The two come apart whenever a per-engine build id legitimately
equals another's, which this file's own header and preflight [4] both say is BY DESIGN. It happened:
with candor-java published at 0.35.1, a 0.35.1 cut with java out of the set flagged java's TRUTHFUL pin,
and the only value that passed was `0.35.0` — the release carrying three published cardinal sins. It now
asks `gh release view`, and FAILS CLOSED: no `gh`, no network, a rate-limited or auth-failed read all
answer "does not exist", so the violation is still reported.

**`release-stage.sh` reported OK over a release that could not be cut — SOUNDNESS R354.** The
completeness guard counted headings CARRYING `(unreleased)` against those the pattern took, so it
detected a MISPLACED marker and was blind to an ABSENT one. On this very file the two newest sections
carried no marker, `loose == n == 1`, no warning fired — and `_release_notes.sh` then refused at rc=3,
so preflight [9b] failed with a remedy naming the command that had just reported OK. Replaced with a
POSTCONDITION on the text the run produced: is the NEWEST dated section stamped for this release, since
that is the section published.

**`bin/assert-audit.sh` gained a STRUCTURAL arm — SOUNDNESS R339.** The tool exists to catch a safety
assertion that ships with no test beside it, and it found them by matching words. That failed three
times: it missed a FALSE purity claim (R332), then missed `stay pure` where its list held `stays pure`
(R336), then missed *"COMPILED IN, no disk read"* and *"no caller is over-charged"* on the very next
commit. The space of ways to assert safety in prose is open-ended, so the detector's negative could
never mean "nothing was claimed" — and the negative is the answer that gets believed. It now also asks
a question that needs no vocabulary: **did an effect-classification RULE change with no fixture beside
it?** Measured against real history, that catches `eb31dcc`, which added 24 calibration-ceiling rows
with no test — and a later commit rewrote that same table and silently dropped nine of them. Narrow by
design (one rule file per engine, comment-only edits excluded) because this arm FAILS a commit.

**Corpus evidence no longer lives under `$TMPDIR` — SOUNDNESS R306/R307.** macOS sweeps the per-user
`/var/folders` tree, and a HOLLOWED corpus — directories intact, files gone — makes a differential
print ADDED 0 / REMOVED 0 / CHANGED 0, which is exactly what a correct, safely-inert change prints.
Four sibling harnesses across candor-java, candor-swift and the umbrella now default under `$HOME`, and
acquisition is tested by CONTENT rather than by the presence of `.git` (a gutted checkout keeps
`.git/hooks`, so the old test answered "already got it" forever about a tree with no source in it).
`bin/corpus-ab.py` also stopped describing `--allow-unjudged` as NOT comparing entries it does compare.

## 2026-09-07 — ADVISORY for the published candor-java 0.34.0 and 0.35.0 (FIXED IN 0.35.1) (released 2026-09-09 as 0.36.0)

**If you scan JVM code that schedules work — `Timer`, `ScheduledExecutorService` — read this. Unlike the
2026-09-01 advisory, a blanket `deny <Effect>` does NOT reliably save you here.**

One defect, live in both published artifacts. It is candor-java only; the other three engines are
unaffected. It predates 0.34.0, so downgrading does not help. The fix is on `main` and unreleased.

### The defect

candor-java located a value on the JVM operand stack by summing argument *sizes*. ASM's frame holds one
entry per **value**, and a `long` or `double` counts as two sizes. So a read landed one or two positions
off, and the helper that identifies "which argument is the task you are handing to this scheduler" read
the receiver instead — or ran off the end and identified nothing at all, disclosing nothing.

**The rule that predicts it:** argument *k* is misread iff a `long`/`double` sits at position ≥ *k*, and
the receiver is misread iff the descriptor holds one anywhere. Every JDK scheduling verb puts a `long`
immediately after the task.

### What is NOT affected

- **Every other engine.** rust, ts and swift do not share this code.
- **`submit`, `execute`, `CompletableFuture.*Async`, `new Thread(r)`, `Timer.schedule(TimerTask, Date)`** —
  their descriptors carry no wide primitive, so the arithmetic cancels. Verified: 183 of 199 methods
  checked across the hand-off, stored-stream and dispatch tables are clean.
- **A blanket `deny` still fires *if* something else in the same scan independently reports the effect** —
  which is how this survived so long. It is not a guarantee.

### What IS affected

Over a class where the scheduled task is the only route to the effect, **all four policy forms exit 0** —
blanket `deny Unknown`, blanket `deny <E>`, `deny <E> Unknown`, and `pure` scoped to the caller. Measured
on the published 0.35.0 jar downloaded from the release.

| surface | methods |
|---|---|
| `java.util.Timer` | `schedule(TimerTask,long)`, `(TimerTask,Date,long)`, `(TimerTask,long,long)`, `scheduleAtFixedRate(TimerTask,Date,long)`, `(TimerTask,long,long)` |
| `ScheduledExecutorService` and `ScheduledThreadPoolExecutor` | `schedule(Runnable,long,TimeUnit)`, `schedule(Callable,long,TimeUnit)`, `scheduleAtFixedRate(...)`, `scheduleWithFixedDelay(...)` |
| streams | `InputStream.skip(long)`, `InputStream.skipNBytes(long)`, `Reader.skip(long)` |
| commons-io and Guava stream utilities (`Rules.STREAM_CONSUMING_UTILITIES`, reached via `callArg`) | `IOUtils.skip`, `IOUtils.skipFully`, `IOUtils.copyLarge`, `IOUtils.toByteArray(in, long)` — each in both `InputStream` and `Reader` spellings — and `ByteStreams.skipFully` |

**And one surface no table bounds.** The same arithmetic fed the receiver-type resolver, and a non-null
result there switches *off* the class-hierarchy over-approximation entirely. So **any** virtual or
interface call whose descriptor carries a `long`/`double`, with a `new` on the stack below the receiver,
could lose its call edge — `new StringBuilder().append(h.work(1L))` is enough. This is not enumerable
from a method list.

Worked example, three lines:

    static ScheduledExecutorService EXEC = Executors.newScheduledThreadPool(1);
    void go(Runnable r) { EXEC.scheduleAtFixedRate(r, 0L, 100000L, TimeUnit.MILLISECONDS); }

`deny Unknown` → **exit 0**. The caller is absent from `functions[]` entirely — a positive purity claim
over a method handing arbitrary caller-supplied code to a scheduler.

**CORRECTED 2026-09-07, after review — the table above was bounded by three tables and there is a FOURTH.**
The first version of this advisory listed 16 methods across the hand-off, stored-stream and dispatch
tables. It missed `Rules.STREAM_CONSUMING_UTILITIES`, reached through the same helper (`callArg`) with the
same defect — whose own javadoc in the fix already said it "was absent from R248's own list of affected
helpers". So the published text inherited an audit boundary drawn around its own trigger. Eight more
methods were silent on 0.34.0 and 0.35.0, measured on the published jars, and **`IOUtils.copyLarge` and
`IOUtils.skipFully` are far more common in real Java than `InputStream.skipNBytes`, which the original
table did list.** If you use commons-io or Guava streams, you were affected and the first version of this
advisory told you otherwise.

**How to re-verify after upgrading, because the exit code may NOT move.** `deny <E>` and `pure` scoped to
the caller exit 0 on 0.35.1 too, by design: the scheduled task is opaque, so there is no concrete effect to
deny, and `pure` denies everything except `Unknown`. What changes is a DISCLOSURE, not a verdict — 0.35.0
omits the method from `functions[]` entirely, while 0.35.1 reports it with `unknownWhy: ["task-handoff:…"]`
and prints `note — N method(s) PASS the policy but are Unknown (purity NOT verified)`. **So do not
conclude from an unchanged exit code that you were never affected.** Gate with `deny Unknown` or
`deny <E> Unknown`, or run `candor unverified`, and read the note. Where the effect is known concretely
through a dependency report, `deny <E>` and `pure` do flip 0 → 1.

**If you install through `candor update` or Homebrew, check what you actually have.** The umbrella's java
engine pin was left on the family line when 0.35.1 was cut, so the front door kept serving 0.35.0. That is
fixed on `main`, but Homebrew users take the umbrella tarball and will keep receiving 0.35.0 until the
umbrella is re-cut. Verify with `candor --version`; if it reports candor-java 0.35.0, take the jar or the
native binary directly from the v0.35.1 release.

### What to do now

1. **Upgrade to 0.35.1 and re-scan.** It carries the fix; nothing else does. Until you re-scan on it,
   treat every scheduling-related verdict on JVM code as unverified — including green ones, which is the
   direction that matters here.
2. **A blanket `deny` is not a backstop here.** Check by hand whether the scheduled task's effect is
   independently reported elsewhere in the same scan; if it is not, the gate was passing on nothing.
3. The same applies to `skip`-based byte movers and to any virtual call with a wide primitive in its
   descriptor.

### Status

**RESOLVED — released in candor-java 0.35.1 on 2026-09-07**, a patch on the unchanged spec 0.35 floor.
The fix is `d1ad75f` — one authority counting values, nine call sites routed through it, six size-summing
copies deleted. Verified live: the jar, `candor-linux-x64` and `candor-macos-arm64` all resolve at the
`v0.35.1` tag. **Re-baseline rather than diff against a 0.34.0 or 0.35.0 report** — this fix both ADDS
charges that were silently missing and REMOVES four that were fabricated (a `task-handoff` Unknown raised
against a provably pure program), so rows move in both directions and a disappearing row is not
automatically a regression. Tracked in `candor-spec/SOUNDNESS.md` as **R248**, **R258**
and **R274**, each with its measurement, plus **R275** recording why the existing test suite passed over
this for two releases: its one relevant assertion was green because the misread landed on a value that
answered the same way.


## 2026-09-03 — [10]'s dedupe stops letting a cancelled twin outvote its successful sibling (released 2026-09-09 as 0.36.0)

- **`bin/assert-audit.sh`: `TEST_RE`'s directory alternatives now require a real script/source
  extension — SOUNDNESS R158.** The 2026-09-02 widening that added `(^|/)(ci|soundness|conformance|
  eval)/` (to stop crediting 0 of 9 tracked `eval/**/*.sh`) matched ANY file under those trees, extension
  or not — and the pre-existing `(test|tests|Tests|spec|specs)(/|$)` alternative had the identical flaw.
  A reviewer's 14-file battery showed both crediting doc/results companions (`eval/RESULTS.md`,
  `ci/README.md`, `conformance/.gitignore`, `soundness/TODO.md`, `spec/overview.md`, `test/README.md`,
  `docs/tests/plan.md`, …) as test coverage for an added safety assertion — 12 of 14 wrongly credited.
  Both alternatives now require the path to end in `.mjs`/`.js`/`.ts`/`.py`/`.sh`/`.java`/`.swift`/`.rs`/
  `.kt` (the extensions this file already used elsewhere, plus `kt` for candor-java's
  `soundness/KotlinProbe.kt`), checked against every repo's actually-tracked test/gate files so no real
  case regresses. `--selftest` gained two cases (a doc file under `eval/` must FAIL; a real script under
  `eval/` must still PASS) — now 6 cases, still both directions. Re-run against the candor-ts historical
  anchor (`7ecda11` FAILS, `c53baa2` PASSES) and against the 0.35.0 round in all four engines: no
  pass/fail flips; the only change is that rust's "test files also changed" listing stopped naming
  `Cargo.lock`/`.tsv`/`.gitignore`/`.toml`/`.json` fixture files as if they were tests.

- **`bin/_ci_verdict.py`: a `success` now wins its workflow group outright, instead of "whichever gh
  lists first."** Measured during the 0.35.0 cut: candor-rust's push of `75053f1` produced TWO
  `realworld-oracle-deep` runs created in the same second — one `success`, one `cancelled` (the
  workflow's own concurrency group killing the duplicate trigger) — and release-preflight's [10] read
  the cancelled twin, failing a preflight whose repos were all actually green. The prior fix (trust
  gh's newest-first order, never re-sort) already documents that same-second ties have no reliable
  order at all; this extends it rather than replacing it — within a workflow's group of runs at one
  commit, a `success` wins wherever gh lists it, and only when NO run in the group succeeded does it
  fall back to the first-occurrence rule, unchanged. A workflow with no successful run still fails, and
  a run still `in_progress`/queued with no successful sibling still makes [10] wait. `bin/release-test.sh`
  gained direct coverage of the measured pair (both listed orders) plus a control proving a same-second
  tie with no successful run still fails.

## 2026-09-02 — the pre-release review round: five instruments corrected, and the 0.34.0 advisory's bound retracted (released 2026-09-03 as 0.35.0)

- **Cross-repo pins moved to 0.35.0 after publish** (`bin/candor` `ENGINE_PIN`, `adopt/candor.yml`
  `CANDOR_JAVA_VERSION`, `adopt/candor-digest.yml` candor-agents tag, the VS Code `candorTsVersion` and
  extension version, the JetBrains `candorTsVersion`/`candorJavaVersion`). Until this lands, `candor
  update`, brew, jbang and both IDE plugins keep serving the previous line however much is published.

- `bin/ci-watch.sh`: an UNPUSHED young HEAD read as "GitHub has not created the run yet" — the <90s
  age proxy fired before the is-it-on-origin question. It now checks `merge-base --is-ancestor HEAD @{u}`
  first and reports NOT PUSHED.
**Correction to the 2026-09-01 advisory
([jump to it](CHANGELOG.md#2026-09-01--advisory-for-the-published-0340-engines-released-2026-09-03-as-0350)):
its "What is NOT affected" section claimed that an unscoped `deny <Effect>` gate is unaffected by the four
defects it lists — that claim is RETRACTED.** It was true of the four defects then in hand and was never a
property of the engines; it is now falsified in all four (candor-spec SOUNDNESS R99, R122, R125, R130):
each has a shape where a blanket `deny` also misses the effect. The full correction, with per-engine
measured bounds and no unpinned prevalence numbers, is drafted and awaits the owner's sign-off; until it
replaces that section, treat the "not affected" bound in the advisory below as withdrawn, wherever you are
reading this from.

Everything else here is `bin/` — the instruments the family trusts — and each entry is a measured failure
of one of them, not a feature.

- **`bin/_release_notes.sh`: `head -80` cut every engine's release body mid-sentence, before the
  published-sin entries.** Measured against the ⟨0.35⟩ CHANGELOGs: rust's section is 269 lines, java's
  304, ts's 758, swift's 360 — all four were truncated well short of their own R-numbered entries, with
  nothing in the GitHub release body to say so. Replaced the line cap with a 120000-byte cap (under
  GitHub's 125000-character release-body limit), which lets every one of those sections through whole,
  and a "Full notes: CHANGELOG.md in the repository" trailer that is appended only when the cap actually
  cuts something.
- **`bin/release.sh` step 6's full-cut branch printed an incomplete pin remedy.** The scoped-cut branch
  lists `integrations/vscode/package.json`'s and `integrations/jetbrains/gradle.properties`'s
  `candorTsVersion`/`candorJavaVersion` pins; the full-cut branch (`rs_is_full`) omitted the same three
  lines, and nothing downstream catches the gap — release-preflight [3] treats them as advisory
  pre-publish (`PINS_ADVISORY=1`) and `release-verify.sh` excludes them by design. Now prints all three,
  unconditionally, matching release-preflight [3]'s own `checkpin` calls.
- **`bin/assert-audit.sh` is new: a diff that ADDS a safety assertion and changes no test FAILS.**
  Measured across all four engines in one round: every ⟨0.35⟩ fix carried a comment asserting a property
  (*"PROVEN — not guessed"*, *"inert"*, *"already works"*) and every one was false, and three converted
  directly into a silent under-report. The tool does not judge the assertion — no grep can — it asks the
  cheaper question that would have caught the real case: did you add a test in the same change?
  `candor-ts 7ecda11` asserted PROVEN and shipped zero tests; `assert-audit` fails that exact commit and
  passes its repair, and `release-test.sh` §17 replays both as a standing fixture. Two corrections since:
  it credited **0 of 9** tracked `eval/**/*.sh` (four of them CI gates), so a diff made entirely of gates
  could never pass (`4e839da`); and its selftest captured output it never printed, which was a live
  `shellcheck` red (`910978c`). **Known and open:** the widened test pattern is now OVER-wide — a review
  measured it crediting `eval/RESULTS.md` and `ci/README.md` as test coverage — and it cannot see an
  in-file `#[test]` its own header claims to count. Both tracked; neither fixed here.
- **`bin/gate-run.sh`: two live gates self-skipped past all three SELFSKIP arms and read as OK**
  (`47dc861`). The delimiter set the arms split on lacked `;`, so a gate whose own last line said it did
  not run was counted green. A review later established a larger gap the tool cannot close by widening a
  regex: gates inside `run: |` blocks — including candor-java's `ci/self-gate.sh`, the exact gate from the
  four-red-commits story in CLAUDE.md — are reported as *"block lines not auto-run"* and must be run by
  hand. The exit code already refuses to be green over them; the header comment calling them inert
  fragments was wrong and is the thing to fix next.
- **`bin/ci-watch.sh`: the cancelled→PENDING exemption asserted a cause four repos cannot have**
  (`5f2b51a`). It now requires a literal `cancel-in-progress: true` in the workflow and fails closed on a
  plain workflow, an unevaluable `${{ }}` expression, and an absent file — eight cases in the selftest.
  Its "newest run is red on an EARLIER commit" line is what surfaced a `coverage-gate-refresh` job that has
  never once been green (SOUNDNESS R157).
- **`.github/workflows/release-scripts.yml` checks out candor-ts as a sibling** (`e7564a0`).
  `release-test.sh` §17 replays two real candor-ts commits; without the sibling those arms `note_skip`, and a
  skip is a failure under CI by design — so the job went red the moment §17 reached the runner. The fix is
  the checkout, not a softer guard. **It forces a push order:** one of the two commits was unpublished
  until this round, so candor-ts must be pushed before or with the umbrella, and the step fails naming
  that cause rather than letting §17 blame a missing tool.
- **CLAUDE.md gains two dispatching rules from measured failures:** name each agent's SOUNDNESS row ID
  (three of three invented a colliding one), and never reclaim scratchpad disk mid-wave (it destroyed a
  running agent's A/B evidence). A review then found the row-ID rule as worded — *"read the last row and
  add one"* — itself produces a collision when rows are appended out of order; the correct rule is the
  maximum ID — reworded in the same push, with the command that computes it.

**A brief mixed-family window is designed into this release, not a defect.** Between the engines
publishing (step 2) and the cross-repo pin bump landing (step 6), the umbrella's own pins still name
0.34.0, so `candor doctor` reports SPEC DRIFT (0.34 vs 0.35) for jbang/adopt/IDE users who install in that
gap — it closes the moment step 6's commit lands, and no path through `release.sh` leaves it open.

## 2026-09-01 — ADVISORY for the published 0.34.0 engines (released 2026-09-03 as 0.35.0)

**If you pin candor 0.34.0, read this. If you use blanket `deny <Effect>` gates, you are not
affected.**

Four defects are live in the published 0.34.0 artifacts. **None was introduced by that cut** — all
predate it, so downgrading to 0.33.1 does not help; it has them too. Three are silent under-reports
and one is a fabrication. Fixes for three are on `main` and unreleased.

### What is NOT affected

**An unscoped `deny <Effect>` still fires in every engine.** Measured in each: the effectful unit is
itself still present in the report, so a blanket gate exits 1 as it should. If that is how you gate,
nothing here changes your results.

### What IS affected: the reachability surface

Scoped and layered policies, and `path` / `callers` / `impact` / `gains` / `tour` / `fix-gate`. A
function that *causes* an effect can be missing from the report, so a rule scoped to it passes.

| | engine | shape to look for |
|---|---|---|
| CHA completeness | java, ts | a lambda/closure stored and invoked later, where the interface has **one or more** declared implementors. With zero it is honestly `Unknown`; adding one unrelated implementor silences the real caller |
| R73 | swift | a method call whose receiver is a **module-scope `let`/`var`** — no protocol or closure needed |
| R71 | rust | a closure invoked through an **`if let` binding** (`if let Some(f) = &self.cb { f() }`); the direct-field form was always honest |
| R74 | swift | scanning a tree with **multiple SwiftPM executable targets** merges every target's top-level code into one `<main>` entry, so a pure target can inherit another's effects — a FABRICATION, the opposite direction |

Worked example, five lines, no protocol or closure involved:

    final class Worker { func doWork() { /* writes a file */ } }
    let worker = Worker()
    func invoke() { worker.doWork() }

`deny Fs invoke` → **exit 0, `policy ✓`**. `path invoke Fs` → "no function matching".

### What to do now

1. **Prefer an unscoped `deny` as a backstop** until the next release. It is unaffected by all three
   silent defects.
2. If you rely on scoped rules, **check the shapes above by hand** in the layers you gate.
3. Re-run now: 0.35.0 ships all four fixes below. The hold on R74 — "we are not shipping a rung with
   known unfixed defects" — is why this release was not cut until it closed.

### Status

**All four ship in 0.35.0**: the CHA completeness vein (java, ts — PART 87, commits `a294b86`,
`5fa3417`, `8599ec0`), R73 (swift `3e14728`), R71 (rust `3cf055d`), R74 (swift `819fac6`). R74's fix did
not split the merged entry: a tree with multiple SwiftPM executable targets still produces exactly one
`<main>` row, but that row's *location* now resolves to the target actually causing the effects (the
dirty one) instead of whichever target the scan happened to attribute it to — a pure target no longer
inherits another target's effects under its own name. Tracked in `candor-spec/SOUNDNESS.md` as R71–R74,
each with its measurement.


## 2026-08-31 — UPGRADING FROM 0.33.1: re-baselining is not review (released 2026-08-31 as 0.34.0)

- **Cross-repo pins → 0.34.0** (`bin/candor` `ENGINE_PIN`, `adopt/candor.yml`,
  `adopt/candor-digest.yml`, the vscode + jetbrains `candorTs`/`candorJava` pins). These name
  PUBLISHED artifacts, so they move only after the engines exist — `release.sh` step 7 refuses
  to cut the umbrella until they do, because brew hashes the umbrella tarball and a 0.34.0
  front door pinned to 0.33.1 would keep `candor update` installing the previous engines.

**Read this before upgrading a gate that already passes.** ⟨0.34⟩ is a NON-ADDITIVE rung, and the
engine wave shipped alongside it CORRECTS the classifier in both directions. The corrections are
right; the risk is that one direction is invisible to every instrument we have.

**The load-bearing sentence.** After you regenerate a baseline, **diff the new baseline against the
old**. Effects this release *removes* will never trip any gate, because `gains` and the baseline guard
alarm only on effects APPEARING. Measured on real code: candor-rust drops effects on **110 functions
across 257 crate-versions** (including `Db` on `rusqlite::Connection::from_handle` and `Fs` on
`tempfile::tempdir()`), and candor-swift removes **179 `Unknown` rows** across 13 packages. A scoped
`deny` that went quiet after this upgrade needs eyes, not a re-run.

Each of those removals is a fabrication fix — the old engine was charging an effect that never
happened (`format!("{}", guard)` does not run the guard's destructor). But a gate that stops firing
looks identical whether the rule was wrong or the code was fixed.

**What changes, loudly** (these announce themselves, and are fine migrations):

- **`--policy` on the twelve descriptive verbs is now a usage error, exit 2.** It was silently
  accepted and dropped. The diagnostic names the replacement: apply a policy with
  `gate --report <locator> --policy <file>`, or use `whatif` / `fix` / `fix-gate` / `unverified`.
- **MCP and LSP surfaces now refuse over a refused report set.** They previously answered
  `{"ok":true,"violations":[]}` — a clean pass over a scan that had refused. If your agent
  integration starts seeing refusals, it is seeing them for the first time, not newly.
- **candor-agents deny sets get WIDER.** MCP tier resolution is now a UNION rather than
  curated-table precedence, so a server whose name collides with a curated one no longer has its own
  `candorEffects` declaration silently dropped.

**What changes quietly** (the direction to review by hand):

- **candor-swift gains effects in application-shaped code.** 19 construction positions that were
  silently pure now charge — `_ = Guard()`, array and dictionary elements, call arguments, `if let` /
  `guard let` subjects, tuple destructuring, ternary arms. Standalone libraries measured ZERO change;
  the disruption lands on apps with scoped gates.
- **A same-version-string upgrade is the trap.** If you install from git rather than a published
  artifact, both builds call themselves `0.33.1`, the baseline guard keys on the VERSION and not the
  spec, and you get an exit-1 AS-EFF-005 wave attributed to your code over identical source. Upgrading
  to the published 0.34.0 moves the version string and takes the loud path instead.


## 2026-08-30 — the gate-list tools attacked: `gate-run.sh` reported OK over zero gates, and the BSD/GNU fix had left three siblings behind (released 2026-08-31 as 0.34.0)

`bin/gates.sh` and `bin/gate-run.sh` were written this morning to stop a gate list being quietly narrowed
— the failure that let ten silent under-reports reach candor-rust's `main`. Neither had a test. Attacked,
`gate-run.sh` carried the exact defect it exists to prevent, twice:

- **Zero gates aggregated to `OK — every gate ran and passed`, exit 0.** `gates.sh` ran into a
  `2>/dev/null` and its exit status was never read, so an unknown repo name (or a missing workflows
  directory, or a dead `python3`) produced an EMPTY list, the loop ran zero times, and zero failures read
  as success. `bash bin/gate-run.sh candor-old` printed the green verdict. Now: `gates.sh` refuses a name
  it does not know, its stderr and exit status both reach `gate-run.sh`, and an empty gate set is
  INCOMPLETE (exit 2). Attack H — the detector worked, the aggregator discarded it.
- **A gate that reads stdin swallowed the gates below it.** The loop reads its own list on stdin, so
  three gates in, a `run: cat` step ate the rest and the run reported `1 gate(s) run, 1 ok`, exit 0 —
  a silent narrowing indistinguishable from a short list. Fixed with `</dev/null`, and backstopped by an
  ACCOUNTING CHECK: run + skipped must equal the number of gate lines `gates.sh` printed, or there is no
  verdict. That check also closes a third hole — a `case` arm that `continue`d without touching any
  counter, while the file's own header claimed "the count you see is the count that exists".
- **A folded `run: >` step printed as a gate whose command was the literal `>`**, with its body — the
  lines below it — dropped from the output altogether: not a gate line, not a `~` line, absent. Latent
  (nothing in the family uses `>` today) and reachable by writing one workflow. Every block-scalar
  indicator is now recognised, and the real workflows' output is byte-identical.
- **`working-directory:` was dropped**, so candor-spec (`bash check.sh`, under `lean`) and this repo
  (`./gradlew buildPlugin`, under `integrations/jetbrains`) could never be green, and where a same-named
  script exists at the root the wrong one would have run and passed. `gates.sh` now prints it as an
  executable `cd X && …` prefix. An unexpanded `${{ matrix.asset }}` is likewise SKIPped and named rather
  than reported as a FAILING gate — it made candor-java permanently red for no defect of its own.

**And the `stat -f`/`stat -c` portability fix earlier the same day had drawn its boundary around its own
trigger** (AGENT-CORPUS-BRIEF §9), found by grepping the mechanism rather than re-reading the file:

- `date`, **one line lower in the same `printf`**: BSD `date -r EPOCH` renders an epoch, GNU `date -r`
  takes a FILE. Both provenance timestamps rendered empty on every Linux runner.
- `bin/candor`'s `doctor` drift check, a different file, with `stat -f '%m'` **and** `date -r` and no
  fallback at all — on Linux the `-gt` errored to stderr and evaluated false, so "installed build is
  older than your sources" **could never fire**. Confirmed by running the real dispatcher in
  `ubuntu:latest`, old and new, against one fixture.
- The loud NOTE the fix itself added for "stat did not yield an integer" sat behind a `|| return 0` that
  returned first: **unreachable by its own stated trigger**, in a comment written that hour.

New coverage, all proven RED against the pre-fix scripts with the `CANDOR_ROOT` injection held constant
in both arms (25 assertions; both files grew that injection point, for the reason `probe.sh` grew one):
release-test.sh sections 15 and 15b. 15b drives BOTH `date` flavours on one machine by shimming `date`
on `PATH`, because a row with teeth only on Linux is the *teeth only on macOS* defect wearing the other
hat. Section 13 also gained the environment guard 13b already had — on a busy box its rows went red for
a reason that was not the subject, and its first row went **green** for a reason that was not the subject
either: "control==subject is REFUSED, exit 2", and a refusal for being busy is also exit 2.

## 2026-08-30 — the SELECTION machinery: `verify-umbrella.sh`'s skip logic, `probe.sh`'s other two guards, and two files "read but never attacked" (released 2026-08-31 as 0.34.0)

The previous entry in this file gave `verify-umbrella.sh` and `probe.sh` their first dedicated tests, but
scoped itself to "the two exit-code branches that matter most … not the full breadth of wf-steps.py/
wf-expected.py selection, which already carry their own `--selftest`." That scoping missed the actual gap:
those two files' *own* selftests only prove their output is internally consistent, never that
`verify-umbrella.sh` — the code that *consumes* that output (`REQUIRED`, `wf_required()`, the INSCOPE and
dispatch loops) — acts on it correctly. A skip is the easiest place for a false green to hide: a step that
silently does not run looks, from the exit code alone, identical to one that ran and passed. Section 12's
fixture workflow carried no path filter at all, so that consuming code had zero coverage in either
direction.

Three new fixtures, each proven RED on deletion before being kept:

- **Path-filter selection**, both ways: a workflow whose paths the pushed commit does not touch is
  correctly SKIPPED (with its own reason on the DID NOT RUN list, not a bare absence), and a sibling with
  no filter at all still runs beside it. Forcing `wf_required()` to always answer true — the shape a
  future edit could produce by accident — let the should-not-run step through; forcing it to always
  answer false silently dropped the unfiltered one. Both are now caught.
- **The multi-commit range union.** GitHub path-filters a push on the union of every commit's changed
  files, not the tip's alone (`verify-umbrella.sh`'s own comment says so), and the loop that unions
  `wf-expected.py` across `base..SHA` had never been driven. Fixture: two commits pushed together, an
  EARLIER one touching a path-filtered workflow's paths and the TIP touching only docs. Reverting the
  union to `revs="$SHA"` (tip only) reproduced exactly the silent under-selection the comment warns
  about — the workflow read not-required and the step never ran.
- **A broken selector must abort, not silently answer "nothing required."** The `wf-expected.py` call is
  deliberately not `2>/dev/null`-ed, for a documented reason that had never been tested: swallowing its
  failure turns a broken selector into a silent, plausible-looking pass. A wf-expected.py stub that always
  fails now confirms `verify-umbrella.sh` aborts at exit 2 with "the selection cannot be trusted" rather
  than reaching its `OK` verdict; un-swallowing the guard in a scratch copy reproduced precisely that: the
  path-filtered step it should have refused to judge instead reported "not required" and exited 0.

`probe.sh`'s other two headline guards — the ones its own header spends the most words on — got the same
treatment. quiet_tree_check(): a dirty TRACKED file is named as a non-fatal NOTE (an untracked-only file
is not, confirming the `grep -v '^?? '` exclusion); a real `conformance/run.sh` or `cargo build` process
in flight refuses the probe outright (exit 2), each confirmed by deleting the corresponding check and
watching a live process of that shape go unnoticed. provenance(): a binary older than the newest source
file exits 3 and prints STALE (deleting the check let a stale binary probe silently), a fresh binary is
never flagged, and a `.build/release/*` subject is told conformance builds and uses the other one. These
rows are coupled to the real, machine-wide state `quiet_tree_check()` inspects by design — measured live
while writing them, an unrelated `swift build` from another agent on this shared box made every "expect no
refusal" row fail for a reason that was not the fixture, twice. Treated as a SKIP (this file's existing
convention for "a tool this gate needs is not available"), not a FAIL, when the machine is not quiet.

Two files this session's brief named as "read but never attacked directly":

- **`changelog-lag.sh`'s one-`## Unreleased`-per-file guard** (the bottom third of the file, distinct from
  the recency check §7 already exercised) had no fixture at all. Two `## Unreleased` headers above the
  first release now fail with the count and the mechanism named; a single section passes; a *historical*
  `## [Unreleased] (nightly lint)`-shaped heading sitting below an already-numbered release is correctly
  ignored, per the script's own comment about settled history reading as noise. Neutering the count check
  reproduced a real miss: the exact two-Unreleased-section shape this guard exists for read as a clean
  `changelog-lag: OK`.
- **`_ci_verdict.py`'s `try/except` around `json.load`** had only ever been driven through
  `release-preflight.sh`'s stubbed `gh`, which always hands it well-formed JSON — so the one defensive
  line actually in the file had zero direct coverage. Malformed JSON and empty stdin, fed to the script
  directly, both print `ERR` and exit 0; removing the `try/except` turned the same input into an uncaught
  traceback on stderr, exit 1, empty stdout — safe by construction downstream (every caller already treats
  empty stdout the same as `ERR`), but no longer the documented, testable contract the file's own docstring
  describes.

`release-test.sh` closes at 366 assertions, up from 335. Every new assertion above was confirmed RED on
deletion (the guard removed in a scratch copy, the exact fixture re-run, the false green reproduced) and
GREEN restored before being kept; nothing here touched the production scripts themselves, so an ordinary
run of any of them is unchanged.

Left unreached, named rather than silently skipped: `verify-umbrella.sh --docker` (needs a real docker
daemon, so the `DOCKER_SKIP` per-tool-missing path and the image build are untested here) and `--list`
(enumerate-only mode); `probe.sh`'s "swift build" / "gradlew" / "cargo test" arms of the build-in-progress
loop share their mechanism with the "cargo build" arm tested above but were not independently driven.

## 2026-08-30 — `verify-local.sh` gets a CANDOR_ROOT injection point, and four `release-verify.sh` gaps confirmed by mutation (released 2026-08-31 as 0.34.0)

The previous entry's guard-deletion sweep named what it had NOT covered: `verify-local.sh` had no
CANDOR_ROOT-style injection point at all, so its entire pass/fail signal — one line,
`[ -s "$FAILED" ] && rc=1` — had never been driven by anything but a real engine's real suite breaking.
Every other appearance of `verify-local.sh` in `release-test.sh` was as a STUBBED dependency of some
other script's test (the release-rehearsal.sh battery), never as the thing under test.

Fixed by adding the identical `${CANDOR_ROOT:-…}` convention every other release script already carries
(`release-preflight.sh`, `release.sh`, `release-stage.sh`, `spec-bump.sh`, `release-verify.sh`), then
driving it directly: a fixture engine step that fails exits non-zero, names the failing repo+label, and
prints the FAILED verdict; an all-green fixture exits 0 with byte-identical output (elapsed-seconds
aside); a step that fails only AFTER a delay is still caught, confirming the `wait` between launching the
backgrounded steps and reading `$FAILED` — deleting `wait` in a scratch copy reproduced a false
`verify-local: OK` while the failing background job was still running.

A second guard-deletion finding, not merely an untested line: `want()`, the `$ONLY`-scoping helper, was a
plain string compare with no validation. A typo'd engine name, or a valid name whose directory simply
was not checked out, matched zero blocks — no SKIPPED line either, since that only fires when the
directory exists but the toolchain doesn't — and still reached `verify-local: OK — every step of every
engine present passed` having run zero steps. Fixed with an explicit known-engine check (usage error,
exit 2, for an unrecognised name) plus a `NOTHING RAN` verdict (exit 1) for every other route to the same
shape, mirroring — and, unlike `verify-umbrella.sh`'s own version of this guard, FAILING rather than
passing, because there is no legitimate "selection" reason for zero engine steps here.

Applied the same treatment, budget allowing, to the two other release scripts with zero dedicated tests:
`verify-umbrella.sh` (copied into a throwaway git repo carrying a trivial workflow, since its `REPO` is
derived from its own script location rather than an env var — a failing step now provably makes it exit
non-zero) and `probe.sh` (given the same CANDOR_ROOT injection point, then its two headline guards driven
directly: the control/subject differ-check refuses an agreeing pair rather than reporting it as a
finding, and `--concluded` tells a real failure apart from a command that died before printing its own
marker).

Separately: four `release-verify.sh` `bad()` branches had been named by grepping the file for messages
that never appear anywhere in `release-test.sh` — the npm version-mismatch line, both adopt/ pin lines
(`candor.yml`'s `CANDOR_JAVA_VERSION`, `candor-digest.yml`'s `candor-agents@v`), "no pinned download URLs
found", and the artifact-URL version-mismatch line (a `jbang-catalog.json` `script-ref` left at the prior
release while `ENGINE_PIN_JAVA` itself moved on) — but never confirmed by mutation. All four were
confirmed genuine by deleting each in a scratch copy and re-running its exact fixture: every one produced
a false `release-verify: OK` with the check's own line gone. None needed a code fix — every one already
worked — so the fix here is the four fixture batteries (`release-test.sh` §7f/§7g/§7h) that now fail if
any of them regresses. `release-test.sh` closes at 335 assertions, up from 295 before this entry and the
one above it combined.

## 2026-08-30 — the guard-deletion sweep: nine untested `release-preflight.sh` bad() branches, closed (released 2026-08-31 as 0.34.0)

`bin/AGENT-CORPUS-BRIEF.md`'s "THE ATTACKS THAT WORK" §C — delete each guard in turn, does anything go
red? — had never been run systematically over this repo's release scripts. It has now, over
`release-verify.sh` and `release-preflight.sh` first (the two named highest-priority: the last line of
defence, and the pre-cut gate). `release-verify.sh` came back clean on the checks it was pointed at ([3]
the DRAFT-release catch, [7e] the per-engine pin staleness) — both already carry real fixture batteries
(`release-test.sh` §7d/§7e) that fail when their `bad()` line is deleted. `release-preflight.sh` did not:
**9 of its `bad()` branches — [1], [2], [2b], [3]'s STRICT-mode pin check, [4], [5], [6], and both of
[8]'s arms — produced no red anywhere** when deleted, one at a time, and re-run against the full
295-assertion suite (281 before this work). [12] (a spec rung described above its own declared version —
the exact shape of the ⟨0.31⟩ non-additive near-miss) was untested in its entirety, both branches.

Every csfix-built fixture `release-test.sh` already had was internally consistent — same declared spec
everywhere, no stray prior-floor string, matching crate deps, agreeing repo lists, a spec whose highest
rung equals its own version — which is exactly why these checks could run on every row in that file
without ever taking their FAIL branch. A check that never sees its own failure state is untested,
whatever colour the suite prints.

**Method, not counting**: `[10]`'s CI-verdict machinery and `[3]`'s per-engine front-door pins were
_not_ on this list — both already have extensive dedicated batteries (§7b, §8's per-engine-pin rows) that
break on deletion, confirmed rather than assumed by re-checking after the fact.

Fixed by adding §9b to `release-test.sh`: one battery, reusing the existing `csfix` fixture, with a
targeted mutation per check (a one-rung-behind `SPEC_VERSION`, a stray `spec 0.31` comment, a bare-literal
`"spec"`/`"0.31"` pair the [2] regex structurally cannot see, an un-bumped cross-repo pin under STRICT
(non-advisory) mode, a stale hand-maintained build constant, a CHANGELOG that never mentions the floor, a
rust crate requiring a sibling at the prior version, `release-verify.sh` and `changelog-lag.sh` each
edited to check a narrower repo set than `release.sh` publishes, and a SPEC.md rung one ahead of its own
declared version) plus, where the check has one, an explicit CONTROL proving the clean fixture doesn't
already trip it. All 14 new assertions were run RED against the actual deletion and GREEN at HEAD before
being kept — a test that cannot fail is worth nothing, and grep-matching a `bad()` message that only one
line can produce is checked, not assumed, once per row.

**Left unreached, by priority order, not by proof of safety**: `release.sh`/`release-stage.sh`/
`_release_set.sh`/`_release_notes.sh` carry large existing batteries and were spot-checked rather than
swept exhaustively. `release-verify.sh` has a handful of additional `bad()` lines with no matching test —
npm's own version-mismatch line, the `adopt/` pin lines ("no pin found" / "pins X, not VER"), "no pinned
download URLs found", and the artifact-URL version-mismatch line — found by the same method (grep for the
message text in `release-test.sh`) but not confirmed by mutation or fixed. `verify-local.sh`,
`verify-umbrella.sh` and `probe.sh` have **no dedicated tests of their own internal logic at all** — every
reference to them elsewhere in this repo's scripts is as a STUBBED dependency of some other script's test,
never a test of their own branching. `verify-local.sh` in particular has a single line
(`[ -s "$FAILED" ] && rc=1`) that is the entire pass/fail signal for the whole script, untested, and unlike
every other script in this family it has no `CANDOR_ROOT`-style injection point to fixture it with — adding
one is a prerequisite for testing it, not just a test-writing exercise. `changelog-lag.sh` and
`_ci_verdict.py` were read but not attacked directly (the latter is exercised extensively via `[10]`'s own
battery). None of this is claimed clean; it is unexamined.

## 2026-08-30 — the umbrella's first revert sweep: 3 of 9 protected fixes were not (released 2026-08-31 as 0.34.0)

A revert sweep (`bin/AGENT-CORPUS-BRIEF.md`'s "THE ATTACKS THAT WORK" §A: revert the fix, does any test go
red?) had already run against all five ENGINE repos and come back 24/24 protected. The umbrella had never
been swept. It came back 3/9 gaps — each verified by actually reverting the production change in a
throwaway copy (`git show <fix>^:<file> > <copy>/<file>`, never `git checkout <fix>^ -- <file>`, which
would also silently revert any LATER commit that touched the same file) and confirming the new test goes
RED there and GREEN at HEAD.

- **GAP 1 — 97f7ef3 (`workflowName` treated as a unique key) was untested on 3 of its 5 touched files.**
  Every dedupe fixture in `release-test.sh` omitted `workflowDatabaseId` entirely, so all of them travelled
  `_ci_verdict.py`'s FALLBACK branch (key = `workflowName`, because the id was absent) and proved nothing
  about the id-keyed path the fix actually added — the exact mechanism behind `release-preflight.sh [10]`,
  the real release gate. Added a fixture with two rows sharing `workflowName: "ci"` but distinct
  `workflowDatabaseId` (one success, one failure): reverting `_ci_verdict.py`'s dedup key back to
  `workflowName` alone reproduces the bug this commit's own message described — the second file's failure
  silently dropped as a same-name "duplicate" — 2 assertions RED on revert, green at HEAD. A same-id CONTROL
  (a genuine rerun) confirms the fix does not just stop deduping altogether.
- **GAP 2 — 3e0d1e2's page-limit fix (`ci_all_workflows_latest()`) was GREEN, and the test harness's own
  `gh` stub MASKED the gap.** The stub's `run list` (unfiltered) ignored `--limit` entirely and returned the
  whole `$GH_RUNS` array regardless, so no fixture — however crowded — could ever reproduce the "chatty
  sibling fills the shared page and ages a quiet workflow's real failure off it" defect through this
  harness; the existing mixed/allgreen fixtures used only 2 total rows, well under any real page cap, so
  they passed for the wrong reason. Fixed the stub to enforce `--limit N` on the unfiltered path (the same
  cutoff real `gh` applies), then added a 41-row fixture (40 fresh "chatty" runs + 1 older "ci" failure at
  position 41) — reverting `release-preflight.sh`'s NONE-branch back to a single `gh run list --limit 30`
  reproduces the false clear; 2 assertions RED on revert, green at HEAD.
- **GAP 3 — 6d91870's `excluded[].peeked`/`outOfScope` fix landed byte-identically in both
  `candor-review.sh` and `candor-review-source.sh`, but `test-stop-hook.sh` only ever drove the JVM
  variant (`$REV`) with the three new fixtures.** `$SRCREV` (`candor-review-source.sh`) existed in the file
  and was already exercised for the EARLIER incomplete/unanalyzed fix, but nothing wired it to the
  excluded/outOfScope fixtures added alongside this one — a regression in `candor-review-source.sh` alone
  could ship silently. Mirrored all three fixtures (unread excluded class, outOfScope alone, the
  peeked+judgedElsewhere over-charge control) in the source-engine mock shape (`<src> --out <prefix>`),
  plus one end-to-end run through the real Stop hook — matching the existing dual-engine pattern already
  used for the incomplete/unanalyzed fix in this same file, rather than a new abstraction. Reverting
  `candor-review-source.sh`'s hunk alone: 5 assertions RED, everything else in the suite unaffected.
- **Controls.** All 276 pre-existing `release-test.sh` assertions plus the 5 new ones stay green at HEAD
  (281 total); all 73 `test-stop-hook.sh` assertions green at HEAD (7 new); `ci-watch.sh --selftest` and
  `wf-expected.py --selftest` unaffected; `bin/verify-local.sh` OK across all six repos; an ordinary
  all-green run is unaffected. Each gap's revert was verified in a throwaway copy — never on the working
  tree — with only the one targeted file's production change undone, so no other commit's coverage could
  be disturbed.

## 2026-08-30 — the ninth false green: a repo that was never cloned read as "clean and pushed" (released 2026-08-31 as 0.34.0)

- **`release-rehearsal.sh` and `_release_notes.sh` had never been attacked as a pair before today.**
  `_release_notes.sh` held up: near-miss poisons (a `## [0.32.10]` section sitting above the real
  `## [0.32.1]` one, differing only in the version-number VALUE) still selected the right section, and its
  existing REJECT/ACCEPT battery in `release-test.sh` already covers every refusal path by name. The find
  was in the OTHER file, and in the real script it rehearses.
- **The defect.** `git -C <missing-dir> status --porcelain` writes its `fatal:` error to stderr and prints
  NOTHING on stdout — byte-for-byte the same stdout a genuinely clean tree produces. `release.sh` step 0's
  `[ -z "$(git -C "$ROOT/$r" status --porcelain)" ]` cannot tell those two apart, and it had **no existence
  check in front of it at all**. **MEASURED** against the real script: with `candor-java`'s directory
  deleted outright (the ordinary shape of a wrong `CANDOR_ROOT`, or a fresh machine mid-bootstrap —
  [[candor-anya-second-machine]] already cost four wrong assumptions the same way), it printed `✔ all mains
  clean + pushed` and walked straight into step 1. `release-rehearsal.sh`'s mirror of this check (its own
  header calls it "release.sh step 0, without the die") was closer but not clean either: it already tested
  `[ -d "$d/.git" ]` before touching the repo, but on a miss it only printed an informational `⊘` line and
  `continue`d — never calling its own `problem()`, never counting toward `tree_bad` — so the summary still
  read `all 7 repo(s) clean and pushed`, counting the one repo it had just admitted it could not examine as
  evidence that it was fine. Detection worked in both cases; the aggregation around it is what discarded
  the finding, the same shape as every other false green this family has found in its release machinery.
- **Fix.** `release.sh` step 0 now checks `[ -d "$ROOT/$r/.git" ]` before the status/rev-list checks and
  `die`s by name if it is missing. `release-rehearsal.sh`'s arm [1] now treats that same miss as a
  `problem()` (a `✘` row, counted in `tree_bad`) instead of an informational skip, so the summary can no
  longer claim a repo it never examined was clean.
- **Controls, falsified against the pre-fix scripts.** A clean, fully-present fixture is byte-for-byte
  identical before and after in both scripts. With one repo's directory deleted: the pre-fix `release.sh`
  printed the false `✔ all mains clean + pushed` and continued (reproduced on demand); the pre-fix
  `release-rehearsal.sh` printed `no problems found in 4 arm(s)` and exited 0 (reproduced on demand); both
  post-fix runs name the repo, refuse/count it as a problem, and exit non-zero. Two new sections in
  `release-test.sh` (section 1d for `release.sh`, section 10 for `release-rehearsal.sh`), each with its own
  CONTROL row asserting the all-clean fixture stays green — the first draft of these rows reused this
  file's own ambient `$out`/`$rc` scratch variables and silently clobbered a capture an unrelated,
  pre-existing row (the Cargo.lock arm in section 2) reads much later in the file; caught by re-running the
  suite on a quiet machine after ruling out contention from a concurrent agent's own release-test.sh run,
  not by inspection. Renamed to `$rs0out`/`$rs0rc`/`$rhout`/`$rhrc`. 268 → 276 assertions, all green;
  `ci-watch.sh --selftest`, `verify-local.sh` and `shellcheck -S warning` all pass.
- **Also checked and left alone.** `release-stage.sh` and `spec-bump.sh` carry the same
  `[ -z "$(git … status --porcelain)" ]` idiom, but each already guards it with a bare `[ -d "$ROOT/$r" ]`
  skip — a directory that plainly does not exist is not treated as clean there, only as "nothing to check
  here," and both scripts die loudly further down the first time they try to read a file inside it. Lower
  severity, out of today's two-file mandate, not touched.
- **Not checked.** Whether the identical shape reaches `release-preflight.sh`'s own `[ -d "$ROOT/$r/.git" ]
  || continue` guards ([10]'s CI-status loop, [11]'s conformance-reuse stamp) — those guard a DIFFERENT
  question (may this check be skipped for a repo outside the cut) and were not re-derived here; a proper
  sweep of that file was out of scope for this pass.

## 2026-08-29 — `release-verify.sh`'s false green: a stale ts/rust/swift front-door pin read as "live everywhere"

- **The release path's own false green, found the same way as `ci-watch.sh`'s: attack the last line of
  defence, not the steps before it.** `bin/candor` has carried `ENGINE_PIN_JAVA`/`_TS`/`_RUST`/`_SWIFT`
  beside the family `ENGINE_PIN` since 2026-08-25 — each is what its own front door actually reads
  (`npx candor-ts@$ENGINE_PIN_TS`, `cargo install --version $ENGINE_PIN_RUST`, the swift/java download
  URLs). `release-verify.sh` — the only check that runs automatically post-publish (`release.sh` step 8)
  and unattended on a schedule (`release-audit.yml`, weekly) — read and judged **only** the java pin. Its
  npm/crates.io checks compared the registry's *latest* against the version under test, and the swift
  asset check built its URL from that version directly; none of the three ever looked at the pin `candor
  update` reads. **MEASURED**: a fixture with every artifact genuinely published at v0.33.0 and only
  `ENGINE_PIN_TS` left stale at `0.30.0` (a leftover from an earlier one-engine ts patch) still printed
  `release-verify: OK — spec 0.33 / v0.33.0 is live everywhere` — with no disclosure at all, not even a
  note — while `candor update`/`candor init` would keep installing candor-ts 0.30.0 indefinitely. Rust and
  swift reproduce identically; only java was ever asked.
- **A second, opposite defect surfaced while fixing the first.** Java's existing pin check built its
  artifact URLs from the pin and then ran them through a loop that requires every URL to contain
  `/v$VER/` — a rule written for jbang's catalog (which should always name the version exactly). A java
  pin correctly set **ahead** of the family line (the ordinary, expected shape of a one-engine patch still
  in flight — this file's own header already says that state "must not be a red monitor forever") failed
  the family-wide form outright, contradicting the documented intent. `release-audit.yml`'s weekly,
  unattended run would have gone permanently red the first time a legitimate one-engine java patch
  existed.
- **Fix:** `rs_ver_lt()` (`bin/_release_set.sh`) does a plain X.Y.Z numeric comparison (the family's own
  versions carry no pre-release/build suffixes, so no general semver grammar is needed). `rs_pin_report()`
  (`bin/release-verify.sh`) applies the one directional rule to all four engines: on the family-wide form,
  a pin **behind** the version under test is a failure naming the engine, its value and what a consumer
  would still fetch; a pin **ahead** — or any divergence under a scoped `--only` run, which never claims
  "live everywhere" — is disclosed, not failed, matching java's own established behaviour. Java's
  artifact-URL construction now routes a genuinely diverged pin's URLs to a new `pin_urls` array that is
  still resolved (a diverged pin AND a 404 is worse than a diverged pin alone) but not held to the
  `/v$VER/` rule that exists for jbang's catalog, not for this.
- **Controls, falsified against the pre-fix script**: a clean release (every per-engine pin empty) is
  byte-for-byte identical before and after; a stale-behind pin for ts, rust AND swift each independently
  reproduces the false green pre-fix and is caught post-fix; an ahead java pin reproduces the false-red
  pre-fix and passes (disclosed, not failed) post-fix; a behind java pin still fails, now via the correct
  mechanism instead of a coincidental string mismatch; a scoped `--only` run discloses but never fails on
  the identical diverged pin. Ten new assertions in `release-test.sh` (258 → 268, all green);
  `ci-watch.sh --selftest`, `verify-local.sh` and `shellcheck -S warning` all pass; `git diff` for this fix
  touches only `bin/_release_set.sh`, `bin/release-verify.sh` and `bin/release-test.sh`.
- **Not checked**: `release-verify.sh` still does not resolve a *specific* pinned ts/rust artifact version
  on its registry (only the divergence itself, via the version-string comparison) the way java's per-pin
  URL already does — a diverged-but-yanked ts/rust version would be caught as "behind", not additionally as
  "and also gone". The two IDE plugin pins (`candorTsVersion`, `candorJavaVersion`) remain checked only by
  `release-preflight [3]` pre-publish, as before this fix; that asymmetry is pre-existing and untouched.

## 2026-08-29 — `release-test.sh`'s own `gh` stubs regressed behind the eighth-false-green fix

**`release-scripts` CI went red at `ac4a71b`/`a1ab7bf`** on `release-test (fixture tree)`, reproducing
exactly the false clear `[10]`'s NONE branch exists to catch: `✘ [10] NONE branch: the real gate's
failure did not surface`. Bisected to a WORKTREE at `97f7ef3` (the commit immediately before the same
day's "eighth false green" fix) — 258/258 green, no trace of the failure — proving it is not
pre-existing and narrowing it to exactly one commit.

**Root cause: the test's mocks, not `release-preflight.sh` or `_ci_verdict.py`.** The eighth-false-green
fix (`3e0d1e2`) changed `[10]`'s NONE branch from one unfiltered `gh run list --limit 30` to
`ci_all_workflows_latest()` — `gh workflow list` followed by a per-workflow `gh run list --workflow <id>
--limit 1` — so a chatty sibling workflow cannot age a quiet one's real failure off a shared page. That
commit updated `ci-watch.sh`'s own selftest for the analogous `fetch_earlier_commit_rows()` fix, but
`release-test.sh`'s two fake `gh` binaries that exercise `release-preflight.sh`'s NONE branch (the `[10]`
dedupe fixture and the CUT SET section's `GHGREEN` fixture, whose `headSha:"none"` always takes the
NONE branch) still only answered the old `run list` shape. Against the real GitHub CLI this is a no-op —
`gh workflow list --json id -a --limit 100` and `gh run list --workflow <id>` both work exactly as
written, confirmed live against `tombaldwin/candor` — but against these two stubs, `gh workflow list`
returned nothing, `ci_all_workflows_latest()` correctly reported "could not enumerate" (fail LOUD, not a
real false clear), and that unrelated enumeration failure pre-empted the dedupe assertion before it ever
ran, masking rather than exercising the very regression class the fixture was written to guard. Same root
cause produced two more failures the initial report did not separately name: the CUT SET section's
java-only-patch preflight run failed the same way for the same reason.

**The "missing `candor-rust/…`/`candor-ts/…`/`candor-java/…`" lines reported as a second, "pre-existing"
failure are not a separate check** — they are the isolated NONE-branch fixture's normal, by-design
`CANDOR_ROOT` (it never populates sibling repos; it only exists to exercise `[10]`) dumped in full by the
one failing assertion's error message. They disappear entirely once that assertion passes; a prior
"pre-existing, confirmed via A/B against `e2fff48`" label was compared against the wrong side of the
introducing commit (`e2fff48` postdates `3e0d1e2`, so it already carried the bug) and is corrected here —
verified by the `97f7ef3` worktree bisection above, where neither the false clear nor the sibling-repo
dump appears at all.

**Fix:** both stubs now answer `gh workflow list` and `gh run list --workflow <id>` from the same
`GH_RUNS`/`GHGREEN` fixture data already in the test (workflow ids assigned by distinct `workflowName`,
consistently between the two calls), instead of only the retired single-page shape. No assertion was
loosened, narrowed, or reworded — every row in `[10]`'s section and the CUT SET section passes unchanged;
they simply now run against a mock that reflects what `release-preflight.sh` actually calls.
`release-test.sh`: 258/258 (was 254 passed, 4 failed). Controls: `ci-watch.sh --selftest`,
`wf-expected.py --selftest`, `candor.test.sh` and `verify-local.sh` all still pass, and `git diff` for
this fix touches only `bin/release-test.sh` — `ci-watch.sh`, `_ci_verdict.py`, `wf-expected.py` and
`release-preflight.sh` are byte-identical to before it, so their behaviour against a real repo (including
an ordinary all-green one) is unchanged.

## 2026-08-29 — the ⟨0.32⟩ refusal-as-pass sweep, finished: `excluded`/`outOfScope`, five more consumers

- **BACKLOG.md's "the engines fail CLOSED, and every consumer converts that refusal into a PASS" class,
  closed for the last two disclosure keys and the two consumers never checked against any of them.** The
  first pass (below) covered `incomplete`/`unanalyzed`/`judgedNothing`/`refused` across `candor-review.sh`
  / `candor-review-source.sh`, `candor-sarif` and the fingerprint. This pass added `excluded[].peeked` and
  `outOfScope` — checked DIRECTLY, independent of the shared `incomplete` flag a producer is expected (but
  not guaranteed) to also raise — after adversarial fixtures showed a report/gate carrying one of those
  two keys WITHOUT `incomplete:true` fell straight through candor-review.sh's and candor-sarif's existing
  checks into their "build/scan error, not a violation" branch, which the Claude Code Stop hook ALLOWS and
  which candor-sarif rendered as a byte-identical clean, empty-results SARIF. Fixed in `candor-review.sh`,
  `candor-review-source.sh`, `candor-sarif` (plus a BACKSTOP: any `ok:false` gate with empty `results` and
  none of the causes this tool names is now a generic `CANDOR-UNKNOWN-FAIL` caveat rather than silence —
  SPEC keeps adding causes and a boundary drawn around today's list would miss the next one) and
  `candor-fingerprint.mjs` (brought in line with its existing incomplete/unanalyzed fix, for consistency).
  Two consumers had never been checked against ANY of these keys: `bin/candor`'s bare status dashboard
  tallied a report's effects with nothing checking completeness at all, and `adopt/candor-init` — a WORSE
  place to miss it than most, because a `pure <layer>` rule it proposes from an incomplete scan is a claim
  that can fail the very first real gate run over the unread part, shipped under "every rule below
  currently passes." Both fixed with a caveat naming the cause. `excluded[].class`/`outOfScope[].class`
  are engine-chosen vocabulary (SPEC §2 ⟨0.29⟩) and decide nothing in any of these fixes — exercised under
  `dispatch-widened`, the ⟨0.34⟩ class that landed in candor-swift/candor-java/candor-ts the same day this
  round started, to prove the token itself never matters. `integrations/vscode` and `integrations/
  jetbrains` were read, not fixed: both are thin LSP clients spawning a bundled `candor-lsp.mjs` staged
  from candor-ts, so the disclosure logic lives in that repo, not here. Every fix's over-charge control
  (peeked+judgedElsewhere under the SAME unknown class; a genuinely clean/complete report; a real
  violation alongside incompleteness) passes byte-for-byte / key-for-key unaffected.

## 2026-08-29 — three silent-pass holes where a refused/incomplete verdict read as clean

- **The first pass over `integrations/` as its own surface, and the most consequential class found in the
  whole campaign — it defeats every hardening rung the engines have.** Three consumers each converted an
  engine's fail-closed refusal into a clean pass, all the same shape: `incomplete`/`unanalyzed`/
  `judgedNothing`/`refused` were never read. The Claude Code Stop hook's review scripts collapsed "engine
  crashed" and "engine ran fine but refused to certify because part of the target was unread" into the
  same `rc=2`, which the hook ALLOWS ("don't block on a misconfig") — a violation could sit in exactly the
  part the engine admits it never read. `candor-sarif` produced a byte-identical, fully clean
  empty-results SARIF for a REFUSED gate document and an INCOMPLETE one alike — a reviewer reading only
  the persistent Security tab sees an all-clear. `candor-fingerprint.mjs` produced a maximally confident
  badge (`structure: 1`, "100% order") over a report declaring a whole module unread. Fixed: the
  completeness keys are read directly in all three, distinct from a genuine crash/misconfig (which stays
  allowed, verified via an over-charge control in each).

## 2026-08-29 — `ci-watch.sh`'s seventh and eighth false-green mechanisms

- **Seventh: a merge commit read as touching nothing.** `git show --name-only --format=` returns an empty
  file list, exit 0, for an ordinary merge commit, so `wf-expected.py`'s `changed_files()` read a merge
  that genuinely touched a path-filtered directory as "nothing changed" and classified every workflow
  not-required. Fixed by detecting merges (`git rev-list --parents`) and diffing against the first parent
  instead; an unresolvable rev now fails loudly (exit 2) rather than falling through to an empty list.
- **Eighth: one page shared by every workflow in a repo.** `gh run list --limit 40` (`ci-watch.sh`'s
  earlier-commit safety net) and `gh run list --limit 30` (`release-preflight.sh`'s [10], all three call
  sites) are each one page shared by every workflow in a repo — a chatty sibling workflow can age a quiet
  workflow's real permanent failure off it entirely, never returned by the API call at all. Fixed with
  per-workflow queries where no specific commit is known, and server-side `--commit` filtering where one
  is. Both reproduced live before fixing (a real merge commit; a stubbed `gh` with a crowded page) and
  both selftests extended to exercise the real functions against stubs, not copies of their logic.
  Over-charge control (an ordinary green repo) is byte-identical before/after.

## 2026-08-29 — `ci-watch.sh`'s fifth false green: `workflowName` treated as a unique key, and it isn't

- **A different class than the first four: not a swallowed subprocess failure, a data-modeling
  assumption.** GitHub's `name:` field is a display string a human chooses, and does not have to be
  unique across workflow FILES in one repo. Two files (`ci-a.yml`, `ci-b.yml`) both declaring `name: ci`
  make `gh run list` genuinely return two rows for `"ci"` at the same commit — and every place this
  script grouped, deduped, or matched runs by `workflowName` (the primary row dedup, the earlier-commit
  safety net, `median_secs()`'s history lookup) silently treated the two as one workflow, keeping
  whichever row `gh` listed first and dropping the other's run outright, including a genuine failure.
  Reproduced both as the isolated mechanism and end-to-end (a real throwaway repo, a stubbed `gh`): `OK`,
  exit 0, over a `completed/failure` run. Fixed by keying every row on `workflowDatabaseId` — GitHub's own
  numeric per-file identifier, joined back to a local file via a new `wf-expected.py`/`gh workflow list`
  pairing (`wf_path_map()`/`path_for_id()`) — with `workflowName` kept only for the printed label,
  disambiguated with its file when two shown rows share a name. `median_secs()` carried the same
  assumption worse (it *guessed* a workflow's filename from its display name, wrong whenever the two
  differ, and its fallback would have blended two colliding workflows' histories into one median);
  fixed by passing the numeric id directly. `wf-expected.py`'s own TSV changed its identity column from
  the display name to the workflow file, or the two readers would disagree — confirmed live it would
  have (`shell-lint.yml` vs `shell-lint`), which in turn required fixing `bin/verify-umbrella.sh`'s
  `wf_required()` to match by file too (a real regression, caught before landing). The same defect,
  independently present, was also found and fixed in `bin/_ci_verdict.py` — shared by
  `release-preflight.sh`'s CI-status **release gate** — which deduped a repo's latest run per workflow by
  `workflowName` the same way. `verify-local.sh` and `release-verify.sh` swept clean (neither keys on a
  non-unique human string). `--selftest` extended in both `ci-watch.sh` and `wf-expected.py` to exercise
  the real dedup/identity code against a synthetic and a real duplicate-name case, not a copy of it.
  Controls: two same-named workflows (one failing) flip from `OK`/exit 0 to both rows shown, `NOT
  GREEN`/exit 1; an ordinary repo with unique names produces byte-identical output before and after,
  confirmed via `diff` against the pre-fix script on live and synthetic fixtures alike; a duplicate pair
  beside an unrelated clean workflow names only the failing duplicate, by file. Detail, the full
  cross-script sweep, and every control in `BACKLOG.md`.

## 2026-08-29 — `ci-watch.sh`'s third false green: a subprocess read through `2>/dev/null` again

- **`bin/ci-watch.sh` swallowed `wf-expected.py`'s stderr and exit code, so a DETACHED HEAD read as
  "nothing required" instead of an unanswered question.** `wf-expected.py "$d" HEAD 2>/dev/null | awk
  ...` passed no branch argument; on a detached checkout `git rev-parse --abbrev-ref HEAD` answers the
  literal string `HEAD`, which `wf-expected.py` already refuses to guess about — exit 2, an explanation
  on stderr, empty stdout. Discarding that stderr and never checking the exit code let the empty result
  read as "no workflow is required", printing `✔ no run expected` and `ci-watch: OK` over a repo whose
  own workflow declares a matching `branches:`/`paths:` filter. Reproduced end-to-end (a throwaway repo,
  `branches: [main]`, checked out `--detach`, plus a correctly-stubbed `gh` answering a legitimate empty
  "no runs yet") before fixing: `OK`, exit 0, pre-fix. This is the THIRD false green this script has
  produced from a different external subprocess each time, after the argument-parsing bug (`b8c53a6`)
  and the unchecked `gh` calls (`98fe7df`), both below.
  Fixed by mirroring `bin/verify-umbrella.sh`'s already-correct call to the same script: the branch is
  now resolved by `ci-watch.sh` itself (falling back to `main` with a note on a detached checkout, never
  to silence) and passed explicitly, through a new `resolve_required()` function that captures real
  stderr and checks the real exit code — any nonzero exit is now a named, red row, never "nothing
  required". `--selftest` gained two checks exercising `resolve_required()` directly: a real throwaway
  detached repo, and a stubbed `python3` crash. Controls: the defect case flips from OK/exit 0 to a named
  failure/exit 1; a genuinely all-green attached-branch repo produces byte-identical output before and
  after the fix; a mixed clean-plus-broken pair names the broken repo without touching the clean one's
  row. Full detail, the subprocess audit of every other call this script makes, and the sweep of the
  other standing checks for the same call pattern are in `BACKLOG.md`.

- **`bin/ci-watch.sh`: a bogus repo name printed `OK` and exited 0** (`b8c53a6`, 2026-08-28). Zero repos
  checked, green reported — flags now parse before `REPOS` is built, an unknown repo or flag is exit 64
  carrying the known list as its remedy, and the `--wait` re-exec passes the repo list through instead
  of silently watching all seven.

- **`bin/ci-watch.sh`: every `gh` call checked, not just read** (`98fe7df`, 2026-08-28). The "red on an
  earlier commit" safety net (`gh run list --branch main --limit 40`) discarded stderr and never checked
  `$?`, so a `gh` failure on just that call was indistinguishable from "no earlier run exists" and
  printed the same false `OK`. All three `gh run list` call sites now go through one `gh_call()` wrapper
  that captures real stderr and checks the real exit status.

## 2026-08-27 — `bin/AGENT-CORPUS-BRIEF.md`: the corpus-round method, codified (released 2026-08-27 as 0.33.1)

- **`release.sh`'s tag-then-push guard now checks the REMOTE, not the local ref — `rs_tag_and_push`
  (`bin/_release_set.sh`).** `git tag && git push` under this script's `set -uo pipefail` (no `-e`) can
  create the tag locally, have only the push fail, and the `&&` chain simply stops evaluating — no die,
  no error surfaced, the run continues. The rerun guard was `git rev-parse "$tag"`, which is LOCAL ONLY:
  it saw the tag from the dead run and skipped, so the push was never retried and the tag never reached
  origin. For candor-ts (step 2) that meant the OIDC `publish.yml` an origin push triggers never fired,
  surfacing ~25 minutes later at the npm wait with a message pointing at candor-ts's workflow — which was
  never triggered at all. Reproduced directly (a bare-repo `git tag && git push` against a broken remote
  URL, then a rerun against a fixed one) before fixing. Fixed at both of release.sh's own tag sites
  (candor-ts step 2, the umbrella step 7) and in `scripts/update-candor.sh`'s own umbrella tag, which now
  sources the same helper — a rejected push there still fails loudly rather than retrying (this repo is
  single-writer; only the shared Homebrew tap, a different repo, gets the tap's rebase-and-retry). Also:
  `rel()`'s `gh release create … && ok` gained the `|| die` it was missing, naming `gh release upload
  --clobber` as the remedy for a release that was created but whose asset upload failed — the identical
  swallowed-failure shape, one call away. `bin/release-test.sh` gained execution-based coverage against
  throwaway bare repos: a tag already on origin is skipped, a tag local-but-not-remote is now pushed, a
  genuine push failure dies loudly without retrying and is retried correctly on the next run, and the
  ordinary no-failure path is unchanged (243 assertions total, up from 225).

- **`scripts/update-candor.sh`: the Homebrew tap push retries a rejection instead of dying.**
  Measured during the 0.33.1 cut: `tombaldwin/homebrew-tap` carries every other formula this
  maintainer publishes, so a push landing between our clone and our push is the normal case there, not
  an error — an unrelated `ebman 0.35.0` commit rejected this exact push, and by then the umbrella
  release + tag were already cut (irreversible). Recovery was a manual `git pull --rebase` + re-push;
  happened once before too. Now: bounded rebase-and-retry (5 attempts) for the ordinary shared-repo
  race, with a loud failure and a clean `git rebase --abort` — never a silent retry loop — on a genuine
  conflict in `Formula/candor.rb`. `bin/release-test.sh` gained the first execution-based coverage of
  the tap step (stubbed `gh`/`curl`, a throwaway bare-repo pair via `CANDOR_TAP`): a clean-rebase
  rejection now succeeds, a real conflict fails on the first attempt without touching the remote's
  competing commit, and the no-contention path is unchanged.

- **Cross-repo pins move to 0.33.1.** Until they do the release is inert, however much is published:
  `candor update` fetches `releases/download/v$ENGINE_PIN_*`, `cargo install --version` and
  `npx candor-ts@$ENGINE_PIN_TS`, so brew, jbang, `adopt/` and both IDE plugins keep serving 0.33.0.
  Moved here: `bin/candor`'s `ENGINE_PIN` (the family line — the four per-engine pins stay empty and
  follow it), `adopt/candor.yml`'s `CANDOR_JAVA_VERSION`, `adopt/candor-digest.yml`'s
  `candor-agents@v`, and both IDE plugins' bundled-toolchain pins (`vscode/package.json`'s `version`
  and `candorTsVersion`; `jetbrains/gradle.properties`'s `candorJavaVersion` and `candorTsVersion`).
  Pushed only after `candor-ts@0.33.1` was resolvable on npm — the bump is what starts the two IDE
  jobs that `npm install` exactly that version, and pushing it early is what broke 0.16.0 and 0.29.0.

- **`AGENT-CORPUS-BRIEF.md` rule 11: verify locally, treat CI as confirmation.** `verify-local.sh`
  plus `conformance/run.sh` answer in minutes what a queued runner takes an hour to, and the local check is
  STRICTER in at least one place. Half a dozen agents in one session stalled on CI notifications for work
  they had already proven.

- **`CLAUDE.md`: hand every dispatched agent a brief, and tell it to attack the premise.** Measured
  over one session: roughly a third of the mechanisms the coordinator handed agents were wrong or
  backwards while the findings themselves were all real, and every inversion was caught by an agent
  told to stop and report if its brief was wrong — never by the coordinator re-checking itself. Also
  records the two rules that recurred: one owner per repo (an agent finding a problem elsewhere
  reports rather than fixes), and an audit's boundary must not be drawn around its own trigger.

The night of the 0.33.0 cut, a corpus round against the PUBLISHED artifacts (not HEAD) found **thirteen
cardinal sins across all four engines, plus a nine-crate classifier class** — hours after that same
release had passed a three-lens review panel, four-way conformance, CI on seven repos, and
URL-resolving `release-verify.sh`. The method that found them existed only in prompt text handed to
that night's agents; nothing survived the session that could be handed to the next one. Following
`bin/AGENT-RELEASE-BRIEF.md`'s precedent (a short, paste-able brief, not a runbook), the umbrella now
carries its sibling:

- **`bin/AGENT-CORPUS-BRIEF.md`.** Ten rules, each a measured finding, not a preference: calibrate by
  seeding a violation and proving the engine catches it *before* trusting any clean result; scan a
  library as a dependency of a hand-written consumer, not standalone (rust's standalone scans found
  nothing — both real findings came from a consumer exercising the public API); test published
  artifacts and prove the binary's identity AND freshness (`ls -lT`, never `ls -t | head` — a stale
  0.27 jar and a swift binary one minute behind HEAD were both picked by the latter); a comparison is
  only evidence if its arms differ in exactly the thing under test (one finding was false because two
  variables moved at once — ⟨0.32⟩ working as designed); include a tree shape the ecosystem's own
  convention hides (no SPM package ever reaches the zero-exclusion path, because every one excludes
  `Package.swift`); "0 violations" is not evidence until the instrument is proven able to fail
  (`blindspots` once called a silent filesystem walk "every call resolved"); stop and report on a
  cardinal sin rather than finishing the sweep, but say what was left unexamined (three early stops
  left tails later rounds found defects in); a clean result is a LEAD not a conclusion (java read
  clean for two rounds until asking *why*, with an instruction to attack the answer, broke it in one
  attempt); an audit's boundary must not be drawn around its own trigger (a walkdir audit called one
  hole "unique, not a class" and cited `ignore` as the sound model — `ignore` had the same hole one
  constructor over, and a later sweep found nine more victims); and a finding needs a reproduction,
  the larger reliable one over a smaller flaky one. Plus the standing per-engine traps that cost real
  time on recurrence (JS truthiness, Foundation's `1`-as-`Bool` bridging, Gson coercion, a
  `cargo build --release` that exits 0 without rebuilding, swift's "0 tests in 0 suites" and
  `(0 unexpected)` masking crashes, `$?` after a pipe, an unset `--out` dirtying the repo).

  Linked from `TESTING.md` (beside the release brief) and from `bin/corpus.sh`'s own header, which is
  the automated hermetic half of a corpus round — this brief is for the manual, ad-hoc half that
  script doesn't cover: published artifacts and cross-arm comparisons specifically.

- **`release.sh` now calls candor-spec's `publish-floor-notes.sh` automatically, right where the
  coarser-tag skip fires.** candor-spec is the one repo tagged at the CONTRACT version (`v0.33`, no
  patch component), so `rel candor-spec`'s "already released" branch fires on every patch cycle after
  the floor's first cut, correctly — but every cycle still opens a `## [0.33.<patch>]` CHANGELOG
  section nothing in the ladder ever republishes: permanently unpublished, not delayed. Wired in
  (gated on a new `REL_STATE` `rel()` sets, not on set-membership alone, so a NEW contract rung is
  unchanged) as a SOFT failure — a `gh` error here is reported with the exact idempotent re-run and the
  release continues, rather than blocking the pin bump and umbrella cut over a documentation-only
  repo's release notes. `bin/release-test.sh` gained execution-based coverage: the skip fires and the
  refresh runs, a new rung takes the ordinary create branch and triggers nothing extra, re-running
  republishes byte-identical notes, and an injected `gh` failure is reported and the release still
  reaches `release-verify` (258 assertions total, up from 243). The fixture's `publish-floor-notes.sh`
  is a STAND-IN reproducing the real (candor-spec-owned) script's calling contract, not a copy of the
  file itself — `release-scripts.yml`'s `actions/checkout@v4` fetches this repo alone, so a row that
  `cp`'d the sibling's real file would pass on a dev machine carrying that checkout and then find
  nothing in CI, which this file's own `note_skip` rule turns into a hard failure. Caught by actually
  running `bin/verify-umbrella.sh` against the committed rev before calling this done, not by reading
  the row.

## 2026-08-26 — release tooling: four fixes from the 0.33.0 cut retrospective (released 2026-08-27 as 0.33.1)

The 0.33.0 cut took **three aborted `release.sh` runs**; every abort was a gate correctly catching a
change made mid-cut by someone who didn't know that gate's contract. Four fixes, no engine or spec
change:

- **`just preflight-cut`.** `bin/release-preflight.sh` check `[3]` (cross-repo pins) is strict by
  default and honours `PINS_ADVISORY=1` — `release.sh` step 0 and `just rehearse` already set it, but
  `just preflight` did not, so on a family cut it ALWAYS exited 1 pre-publish with ~11 pin rows whose
  own remedy text says "update AFTER the release is published." A gate that always fails before the
  thing it gates trains an operator to read past a red result; it cost a reviewer's whole pass to find
  the env var. New recipe sets `PINS_ADVISORY=1`; `preflight`'s own comment now says which one to use
  before a cut. The strict default is unchanged — still right post-publish and for health checks.

- **`bin/AGENT-RELEASE-BRIEF.md`.** A short, paste-able brief for any agent working during or near a
  release: CHANGELOG lines go into the version section that's ALREADY open, never a new `## Unreleased`
  (an empty one makes `release.sh` publish the previous version's notes — this aborted run one of
  three); report findings immediately, never poll CI; verify after the last edit, not before
  (`spec-bump.sh` rewrites SPEC.md, and the MUST ledger is keyed by statement SHA); one owner per repo
  and per shared file. Linked from `TESTING.md`.

- **`release.sh` now runs `release-verify.sh` itself**, as step 8, scoped identically to the cut.
  `release-verify.sh` is the only step in the ladder that RESOLVES a pinned URL and a GitHub Release
  rather than string-matching it — on 0.33.0 it was the only thing that caught candor-swift's release
  sitting in DRAFT state, serving 404 on every asset while the API reported the asset itself
  `state=uploaded`. Until now it was a separate command an operator had to remember to run after
  "DONE." A verify failure now surfaces with release-verify's OWN exit code and output (never folded
  into a generic `die`), because the publish already happened and that fact matters to whatever calls
  this script.

- **Draft-release detection, in `release-verify.sh`'s `[gh releases]` check.** Deleting a git tag
  silently converts its GitHub Release to a draft, and a draft 404s on every asset URL regardless of
  what the API reports about the asset's own state (`state=uploaded` and all) — measured exactly on
  0.33.0's candor-swift release, whose tag was deleted and re-pushed to recover an orphaned workflow
  run. `gh release view --json isDraft` is now checked alongside `tagName`; a draft fails the run
  naming the cause and the remedy (`gh release edit <tag> --draft=false`) instead of leaving the 404 to
  be diagnosed cold, later, by whoever's `candor update` breaks.

All four are covered by `bin/release-test.sh` (`release-test: OK — 193 assertions`, up from 188): each
new check has a fixture proving it fails before the fix and passes after, including release.sh
preserving release-verify's own exit code on a simulated failure and a simulated draft release being
caught and named.

A code-review pass on this same night's work found three more — the shared thread across all three is a
check reporting success while the thing it checks did not happen:

- **`release-preflight.sh` `[10]`'s per-workflow dedupe (added the same night, above) sorted duplicate
  runs by `createdAt`, which `gh` reports at whole-second granularity.** Three workflows from one push
  shared a second; the stable sort left the tied pair in `gh`'s own order, and "last write wins" then
  picked whichever one `gh` happened to list SECOND — not whichever was newest. Swapping the two objects
  in the input flipped the verdict over identical facts. Fixed by adopting `bin/ci-watch.sh`'s already-
  proven rule instead of a third independent one: never re-sort, trust `gh`'s newest-first order, keep
  the first occurrence per workflow. Both call sites (`[10]`'s initial read and its post-wait re-check)
  now share one implementation, `bin/_ci_verdict.py`, so they cannot drift apart again.

- **`release-verify.sh`'s draft check read a FAILED `gh` call as "not a draft."** `draft=$(gh ... 2>/dev/null)`
  left `draft` empty on a transient failure — network blip, secondary rate limit, the same 409s/403s that
  motivated the check — and empty is not `"true"`, so it took the `ok` branch. Now one combined
  `--json tagName,isDraft` call distinguishes three outcomes: confirmed draft, confirmed not-draft, and
  could-not-determine — the third fails loudly and names the cause, rather than reading as confirmed.

- **`candor-java/.github/workflows/native.yml`'s tag-dispatch upload (added the same night) depends on
  the operator picking the release tag in the `workflow_dispatch` ref dropdown.** Its default is `main`,
  and right after a cut `main`'s tip and the tag are the same commit — the natural mistake. Dispatching
  against the default silently skipped the upload while build, parity and smoke all still passed green,
  which `release-preflight [10]` (keyed on `headSha` alone) would have read as evidence the upload
  happened. The workflow now refuses a `workflow_dispatch` that is not against a tag ref outright, naming
  the fix, and separately refuses one against a tag with no Release yet or one that already carries the
  asset it's about to upload — the two ways `softprops/action-gh-release`'s create-if-missing and
  `overwrite_files: true` defaults could turn a wrong-tag mistake into a silent one.

`bin/release-test.sh` gained 12 more assertions for the first two (`release-test: OK — 205 assertions`);
the third is exercised by hand (RED then GREEN transcripts), since this repo owns no fixture harness for
GitHub Actions trigger/ref logic.

A second code-review pass, over the umbrella specifically, found three more:

- **`release-preflight [7b]` ("every CI workflow declares a timeout") checked the FILE, not the job.**
  It was `grep -q timeout-minutes "$wf"` — a string search over the whole workflow — so a file with TWO
  jobs, one carrying `timeout-minutes` and one not, matched on the first and never looked at the second.
  `.github/workflows/jetbrains.yml`'s `plugin-verifier` job had no timeout while `build` did, and [7b]
  reported the file clean the whole time — exactly the class of hang [7b] exists to catch, sitting
  behind the gate meant to catch it. `plugin-verifier` now has `timeout-minutes: 60`. [7b] now parses
  each workflow's `jobs:` map (`yaml.safe_load`) and checks every job individually, exempting jobs that
  call a reusable workflow (`uses:` at job level), which GitHub does not accept `timeout-minutes` on.
  Re-running the tightened check against the family as it stands surfaced the same gap in candor-rust's
  `ci.yml` (`stable-crates-macos`, no timeout) — not this repo's to fix, flagged for its own release.

- **`release-verify.sh` printed `urls[@]: unbound variable` to stderr on a scoped cut whose artifact-URL
  array is legitimately empty** (`--only candor-spec`, `--only candor-ts`, `--only candor-agents`, or
  `--only candor-rust` alone). macOS ships bash 3.2.57, where `set -u` treats expanding every element of
  a truly empty array (`"${urls[@]}"`) as unbound; bash 4.4+ does not. The exit code was already correct
  — this was pure noise, on the one script whose whole job is deciding whether a release reached users.
  Fixed with the portable `"${urls[@]:-}"` form already used elsewhere in this family (`changelog-lag.sh`).
  Swept the rest of `bin/` for the same unguarded pattern: every other `${arr[@]}` site either uses a
  fixed non-empty literal or is already behind a `${#arr[@]} -gt 0` guard.

- **`release-preflight [10]`'s NONE branch — the docs-only, no-workflow-triggered path — took the single
  freshest completed run across ALL of a repo's workflows as its informational fallback, unfiltered by
  workflow name.** That mixes unrelated signals: a repo carries workflows on different triggers (push,
  weekly cron, nightly), and whichever one happened to finish most recently decided the verdict for every
  other one too. A stale, unrelated workflow finishing green after the real CI workflow broke would report
  "last CI run green" over a genuinely broken build. `bin/_ci_verdict.py` (the shared dedupe already
  built for [10]'s other two call sites) now accepts an empty head SHA to mean "no commit to match — judge
  every workflow's own latest completed run instead," so one green straggler can no longer stand in for a
  red one elsewhere; the anchor commit shown in the message is still the single freshest run, but display
  only, playing no part in the verdict.

`bin/release-test.sh` gained 6 more assertions for these (`release-test: OK — 211 assertions`), including
a fixture reproducing the exact jetbrains.yml two-job shape and one reproducing a stale-failure-masked-by-
a-fresher-unrelated-success NONE-branch verdict, each shown failing against the pre-fix script and passing
after.

- **`BACKLOG.md` curated against the ⟨0.33⟩ cut.** Closed 9 stale entries against the repos — the
  ⟨0.33⟩/⟨0.30⟩ emission split (root cause corrected: a code defect in two engines, not a fixture gap),
  `whatif`'s untested MCP/LSP surfaces, the ⟨0.31⟩ release hold (superseded — v0.31/v0.32 both released,
  ⟨0.33⟩ shipped), the unevaluable-target convention question (⟨0.31⟩ ruled it), the ⟨0.32⟩ unread-code
  rung (rust/ts/swift now shipped, not just java), R54/R55, and netPartners' stale "three ports open"
  note — plus two found stale while sweeping and not on the filing list: a genuine fail-open (the
  ambiguous-edge false green, now fixed four-way and PART-63-pinned) and the policy-scope exact-segment
  matcher (PART 64). Filed 7 new items, incl. a `[DECISION]` on `receipt`'s TSV caveat shape and the
  ⟨0.34⟩ report-trust design (refusal message names the producer's spec version; opt-in
  `min-report-spec`, with a blanket version floor explicitly ruled out). Re-prioritised by: fail-open
  first, then a gate that cannot fail or passes by not looking, then user-visible correctness, then
  noise/ergonomics.

## 2026-08-26 — ⟨0.33⟩ CUT: the floor moves to 0.33, and a stored report has to be re-scanned (released 2026-08-26 as 0.33.0)

- **`release-preflight` [10] now takes the LATEST run per workflow, not every run.** A superseded
  run was outvoting its own successor. A GitHub Actions stall during this cut created three
  tag-triggered runs and never expanded them into jobs — zero jobs, `updated_at` equal to
  `created_at`, uncancellable (cancel *and* force-cancel return 409 "has not been queued yet")
  and undeletable (403; the API will not delete a run that is not completed). candor-ts's publish
  was re-run via `workflow_dispatch` and succeeded — npm had 0.33.0 — yet [10] read the corpse
  beside it and blocked the umbrella cut with no way to clear it. Both copies of the filter carry
  the fix: the initial read and the post-wait re-check.

- **Cross-repo pins move to 0.33.0.** Until they do the release is inert: `candor update` fetches
  `releases/download/v$ENGINE_PIN_*`, `cargo install --version`, and `npx candor-ts@$ENGINE_PIN_TS`,
  so brew, jbang, `adopt/` and both IDE plugins keep serving the previous line however many
  artifacts are published. `release.sh` step 7 refuses to cut the umbrella until `ENGINE_PIN`
  names this version, because the brew tarball carries the pin.

- **THE FLOOR MOVES TO 0.33 — `scannedUnder`, and a gate that refuses a peek it did not commission.**
  `excluded[].peeked: true` was only ever true *relative to the deny set the producer held* — ⟨0.29⟩
  bounds the peek to effects that policy DENIES — and the report never recorded what that set was. A
  consumer gating with a different deny set therefore got a definite answer to a question nobody asked,
  and it failed OPEN on `gate --report`: the supply-chain route, past every ⟨0.32⟩ control, because the
  class really was read. The envelope now carries `scannedUnder: { "deny": [ … ] }` under exactly
  `outOfScope`'s emission rule, and a gate whose own expanded deny set is not a subset of it, over a
  report carrying any `peeked: true` class, answers `ok: false`, `incomplete: true`, exit 2. Built
  four-way; conformance PART 69 (and PART 70 for the ⟨0.24⟩ advisory verbs). Contract detail in
  [candor-spec's changelog](https://github.com/tombaldwin/candor-spec/blob/main/CHANGELOG.md).

- **MIGRATION — ⟨0.33⟩ IS NOT ADDITIVE, and the cost is measured, not estimated.** If you gate a
  **STORED** report that a pre-0.33 engine produced — committed to a repo, cached between CI jobs, or
  published by a dependency and gated downstream — expect exit 2. Measured over **32 real third-party
  projects, 67 reports, 402 report×policy pairs, all four engines**, published **0.32.1** binaries as the
  producer against **0.33** HEAD as the consumer: **202 of the 265 pairs that pass today — 76.2% — flip
  to exit 2** with the policy unchanged. It is deterministic rather than statistical: a report carrying
  any `peeked: true` class refuses **202 of 202**, a report carrying none passes **63 of 63**, and **26
  of the 32 projects** have at least one.

  **THE REMEDY: re-scan with a 0.33 engine under the SAME policy the gate applies** — not merely *a*
  policy, which is the loose reading this rung exists to close. It discharges the cost in full: **265 of
  265** pairs green again, no residual tax and nothing to suppress. `adopt/candor.yml` scans, writes
  `--gate-json` and enforces the policy in ONE run — its own comment says so in as many words — so a
  repo that adopted candor through the drop-in workflow is **unaffected**: producer and consumer are
  the same run, so `P ⊆ P` holds by construction. What is affected is the shape `gate --report` exists
  for: a report produced once and gated later, or elsewhere, which is the supply-chain route this rung
  found failing open. Legitimate narrowing is not over-charged either — **62 pairs** whose producer's
  deny set genuinely covers the gate's took **0 refusals**, and over the full cross-policy sweep of
  **918 gates**, **529 refuse correctly and none fails open**.

  **The operators this hits are the ones who followed ⟨0.32⟩'s own remedy** — *scan with the policy* —
  because that is exactly what puts a `peeked: true` class into a report. They migrated one rung ago and
  are being asked to migrate again, for a hole that remedy did not close. The wording was the defect and
  the wording is the fix. It fails **CLOSED**.

- **`release-preflight` [2]: the rung you just shipped is the next cut's PRIOR FLOOR.** Staging 0.33.0
  turned [2]/[2b] red on 13 lines and not one was a bump-miss — every one was written *during* the ⟨0.32⟩
  rung (the ts measurement notes, the SARIF identity fixtures, the two comments quoting the aligned
  spelling the grammar was widened for). That is structural rather than bad luck: a rung's own
  measurement notes and fixtures name the floor they were taken at, and one release later that floor is
  the one [2] hunts for. So the check that exists to catch a bump-miss greets every cut with a pile of
  correct history — the "a fixture flagged as a defect trains the reader to skim the list" failure its
  own comment already names.

  Two classifier gaps, both MEASURED over all seven repos rather than argued. **`FIXTURE_PATH_RE` reached
  `test-foo.sh` and stopped at the SECOND hyphen**, so `integrations/github/test-candor-sarif.sh` was not
  a fixture path. That file builds report envelopes *and* gate verdicts side by side; `CONSTRUCT_RE` knows
  the report shape (`{"candor":`) and not the verdict shape (`{"spec":"0.32","ok":false`), so 9 lines were
  called a bump-miss and 35 beside them were not — decided by which envelope a regex happened to know. Its
  `"spec":"0.7"` and `"spec":"0.8"` fixtures have ridden out every bump since July unflagged, which is the
  control: they are quiet only because they are not the *immediately*-prior floor. Widening is the
  SILENCING direction, so it was measured — exactly those 9 lines move, in that one file, nothing else
  family-wide — and the fence still holds, since ADVISORY requires NOT an assertion. Falsified against
  `assert_eq` and the `ok` helper in that same file, plus a shipped constant, a README claim and an
  `adopt/` pin, all of which stay loud. **And `ASSERTION_RE` could not see this family's OWN assertion
  verb**: the umbrella's shell harnesses assert with a helper named `ok`, anchored here as `<lineno>:ok "`
  because bare `ok` is a substring of `token`, `look` and `broken`. It reclassifies nothing today — a hole
  closed before it is stepped in, in the advisory→LOUD direction, which costs noise and never silence.

  The four remaining lines were the artifact's to fix rather than the check's, using the marker the family
  already has: `(spec X.Y, informative)`. After both halves: 0 loud, 45 advisory.

- **`bin/spec-bump.sh` now rewrites the doc and packaging literals by machine, and NAMES the pins it
  must not touch.** The spec version was written by hand in 35 claim occurrences across 19 documents in
  the seven repos, in what turned out to be FOUR spellings — the fourth, a version behind a markdown
  link, put candor-swift's README headline outside its own drift gate. Step 1b rewrites them over an
  explicit ALLOWLIST of 21 documents plus SPEC.md's JSON fences (an allowlist because the 0.27 bump
  proved a blanket sweep destructive — candor-rust's `tests.rs` builds fixture reports at the PREVIOUS
  spec as INPUTS — and because an allowlist under-reaches in the safe direction: a doc it forgets is a
  doc the derived gates redden on). Step 1c prints the three deliberate pins with their exact
  before → after and refuses to edit them, and now FAILS when it cannot locate one, because a missing
  pin reads exactly like a satisfied one. Verified by running the bump for real in a disposable clone of
  all seven repos: an independent oracle written from the grammar rather than imported from any engine
  found every declaration and every gated document at 0.33, nothing left at 0.32, and no fixture or
  backward-compatibility input swept.

## 2026-08-25 — the umbrella's own workflows can be run locally, and the ladder has a dress rehearsal (released 2026-08-26 as 0.33.0)

- **`bin/verify-umbrella.sh` — what `bin/verify-local.sh` is for the engines, for this repo.**
  `verify-local.sh` walks the engine repos; nothing ran candor's own three push-triggered workflows, and
  that gap showed three times in one day. An agent ran four commands in a clean worktree and called them
  "the union of what the three workflows run" — `integrations.yml` runs **nine** steps and exactly one of
  those four commands is one of them, so main went red on the push. `release-test.sh` said 148/148 locally while CI said 8 FAILED,
  because local ran against a working tree CI never checks out. And a reproduction on **arm64** Linux
  reported 18 failures where CI reported 2.

- **The step list is DERIVED, never transcribed** (`bin/wf-steps.py`, new). Every `run:` step in
  `.github/workflows/*.yml` is enumerated from the YAML; add a step to a workflow and it runs here with
  no edit to the runner. A hand-kept list of what CI runs drifts from CI by construction, silently, in
  the direction of running less — and its shortfall looks exactly like a pass. Whether GitHub would
  *trigger* a workflow stays `bin/wf-expected.py`'s question, asked rather than re-implemented.

- **What it did NOT run is part of every report**, counted, with a reason each: a scheduled monitor
  (`corpus.yml`, `release-audit.yml`), a job whose `if:` is false for a push, a step needing a secret or
  an unresolvable `${{ }}`, a workflow GitHub's path filter would not start for this commit.

- **It runs a COMMIT, in a throwaway worktree** — the 148/148 case — and prints the sha it validated.

- **`--docker` reproduces the platform, on `linux/amd64` explicitly.** Measured on the commit before
  `0382c91`: all nine `integrations.yml` steps pass on darwin/arm64, and the dispatcher routing contract
  fails on linux/amd64 with `candor-dispatch: 2 FAILED` — the same **two** CI reported, not the eighteen
  an arm64 run produced. A faithless reproduction manufactures work; `--platform linux/amd64` is not
  optional in it.

- **`bin/release-rehearsal.sh <spec> <version>` — the ladder minus publishing, every failure at once.**
  The 0.32.0 cut discovered failures serially: rust CI red → fix → push → wait → swift red → fix → push
  → wait → spec red, then preflight failures over three more rounds, ~10 minutes a loop. Four arms —
  tree state for every repo (`release.sh` step 0 without its `die` on the first), engine suites, the
  umbrella workflows, and `release-preflight` — run concurrently, none short-circuiting another, ending
  in one numbered list. It refuses without both arguments, because a bare `release-preflight.sh` is
  health mode and its `OK` has been quoted as a release gate.

- **And it says what a rehearsal cannot prove**: CI on a pushed commit, registry state, the publish
  calls' network half, and anything downstream of the release existing.

- **`release-scripts.yml`'s `parse every release script` step was VACUOUS, and is fixed.** Found by
  mutating a script the step names and watching the step pass. `set -e` — GitHub's default `run:` shell
  is `bash -e {0}` — does not fire for a command on the LEFT of `&&`, so `bash -n "$f" && echo "  ok  $f"`
  printed `syntax error: unexpected end of file` for `bin/changelog-lag.sh`, the loop carried on, and the
  step's exit status was the last command's. **STEP EXIT CODE: 0.** The gate whose entire job is to
  notice a parse error could not fail on one. It now collects every failure and exits on the count.

- **`bin/wf-expected.py` takes the target branch as `argv[3]` and refuses on a detached HEAD.**
  `rev-parse --abbrev-ref HEAD` answers the literal string `"HEAD"` in a detached checkout: not empty, so
  its `or "main"` fallback never fired, and matching no `branches:` filter. `verify-umbrella` validates
  commits in exactly such a worktree, and its own first green control printed OK having run 2 steps of 23
  — silently dropping three workflows the commit's paths trigger.

- **`verify-umbrella` states its one deliberate divergence from GitHub on every run**: a real job stops at
  its first failed step; this runs every step of the job, because the point is N problems in one pass.

- **`just verify-umbrella`, `just verify-engines`, `just rehearse`** — the recipes, so the commands are
  discoverable rather than remembered.

## 2026-08-25 — `ENGINE_PIN` splits per engine, so a one-engine patch reaches the front door (released 2026-08-26 as 0.33.0)

- **`bin/candor` now carries a per-engine pin beside the family one.** `ENGINE_PIN` was a single value
  read for the candor-java release tag, `cargo install --version`, `npx candor-ts@…` AND the candor-swift
  tag alike — so no value of it said "java 0.32.1, everything else 0.32.0", and 0.32.1 republished five
  engines with no functional change to deliver one candor-java native-image fix. `--only` had already made
  a one-engine CUT expressible; the front door was the last place the lockstep assumption lived.
  `ENGINE_PIN_JAVA` / `_TS` / `_RUST` / `_SWIFT` default to empty, meaning "follow the family line", with a
  `CANDOR_ENGINE_PIN_<ENGINE>` env seam above them.

- **All four engines, not just java** (the backlog entry named java alone). java was special in occasion,
  not in kind: each engine has its own release channel and its own patch case, an asymmetric override
  would have to be redesigned the first time candor-ts or candor-rust needed one, and four symmetric pins
  let the release guard be **one rule over four engines** instead of a special case. candor-agents and
  candor-spec get no pin — the umbrella never installs them.

- **Every consumer of an engine's version moves with its pin**, which is the half that would otherwise be
  worse than no pin at all: the java release tag, jar filename and fallback URLs; the npx invocation on
  all seven ts routes (query, scan, verify, lsp/mcp, hook-run, doctor, `engine_release`); `cargo install
  --version`; the candor-swift asset; the CI workflow `candor init` generates for that language; and
  `update`'s **stale-native version check** — left on the family line it would have DELETED a correctly
  installed patched engine as stale.

- **Default behaviour is byte-identical, measured rather than asserted.** A harness drives 25
  version-bearing strings through the real code paths on the old and the new dispatcher; `candor doctor`,
  `engines`, `update` and `--version` are diffed whole. All identical. That is why every disclosure below
  is gated on divergence existing rather than printed unconditionally.

- **`doctor` and `engines` disclose divergence, and `update` says it before fetching.** Divergence is now
  expressible, so an operator diagnosing "why is my jvm engine a different version from everything else"
  can see it without reading the dispatcher. Silent when nothing diverges.

- **The update-check notice compares each channel to its OWN pin.** Against the family line alone it would
  nag "0.32.2 is available" about the release the machine is already pinned to, which is how a real notice
  stops being read.

- **Fixed while here, in the safe direction and disclosed:** every reader of `~/.candor` picked the jar
  with `ls candor-java*-all.jar | head -1`, and `ls` sorts **ascending** — so with two jars stashed the
  dispatcher ran the OLDEST while `candor update` reported the newest. Already reachable (an update at
  0.31 followed by one at 0.32 leaves both, and `update` removes a stale *native binary* but has never
  removed a stale jar); per-engine pins make two jars an ordinary state. `java_jar()` now takes the pinned
  jar, else the newest by version, glob-driven.

- **The release tooling asks the same question in both places.** `bin/_release_set.sh` gains
  `rs_engine_pin` / `rs_pin_violations`, used by `release-preflight [3]` and `release.sh` step 7 so the
  gate before a cut and the gate during it cannot disagree. The rule: every engine this cut publishes must
  resolve `$VER`; every engine it does not must resolve something else, because `$VER` was never cut for
  it and a pin naming a release nobody made 404s on a user's machine. Family-wide this reduces to the
  `ENGINE_PIN == $VER` check that was always there, **plus one it could not express** — a leftover
  per-engine pin holding one engine behind while the family moves past it.

- **So `--only candor-java,candor` now cuts the umbrella too**, and that is the shape a one-engine patch
  takes end to end. `--only candor-java` alone still leaves the front door where it is and says so, with
  the two-repo form printed as the remedy.

- **`release-verify.sh` builds the java asset URLs from the JAVA pin**, not the family line: under a java
  patch those are different versions, and the family line resolves the assets of the release the patch
  REPLACED while reporting the front door verified. Its `ENGINE_PIN` comparison is directional now —
  behind `$VER` fails, ahead is reported and the run continues — because `release-audit.yml` runs the same
  script weekly with `$VER` derived FROM the family pin, where an engine pinned ahead is the ordinary
  state rather than a fault.

- **Every guard falsified: 18 mutations against the code each row covers**, all caught, run in a
  disposable `git worktree` at the exact commit rather than against a working tree only this machine has.
  Two rows had no teeth on the first pass and both are recorded because the shapes recur: a control that
  grepped the **message text**, which `bad` and `note` print identically, so downgrading a failure to a
  remark left it green (it now asserts the ✘ and that the run does not certify itself); and two `java_jar`
  rows in which the pinned jar was also the newest, so they could not tell the pin from the sort. The
  battery refuses to score a mutation that did not change the file, so a regex matching nothing reads as a
  broken row rather than as a passing one.

- **Two of those rows were then RED on `ubuntu-latest` while green on macOS, and the finding is about the
  suite rather than the pin.** `candor update swift` builds its download URL — the only place it names a
  swift version — inside a branch gated on `Darwin && arm64`, because candor-swift publishes only a
  `macos-arm64` asset. Off that platform it prints "macOS only" and names no version at all, so the two
  rows asserted a string that cannot exist there. `ENGINE_PIN_SWIFT` itself is declared, resolved and
  consumed exactly like the other three — **the four pins stay symmetric and the release guard stays one
  rule over four engines**; the asymmetry is one platform-gated branch that predates them. The rows are
  now `Darwin:arm64` / `Darwin:*` / everything-else, each asserting what that platform actually prints,
  with a **visible SKIP counter** (`candor-dispatch: OK (1 SKIPPED …)`) so a row that cannot be measured
  is never read as one that passed. The swift pin's cross-platform coverage is the generated-CI-workflow
  row, which builds `download/v<swift pin>/candor-swift-macos-arm64` everywhere — verified by mutating
  `ENGINE_PIN_SWIFT` *inside a linux/amd64 container* and confirming the suite still goes red there.

- **The process gap was the inventory, not the checkout.** The verification ran in a disposable worktree
  at the exact commit — right, and it caught two vacuous rows — but it ran four commands described as
  "the union of what CI runs". `integrations.yml` runs **nine** steps, and the dispatcher routing contract
  was not among the four. All nine now run, transcribed from the workflow file rather than from memory,
  on `linux/amd64` to match the runner (an arm64 container reported 18 failures, twelve of them artefacts
  of the wrong architecture — a faithless reproduction is its own trap).

- **NOT SOLVED, and it is the honest residual.** `release-audit.yml`'s weekly npm/crates checks compare
  the registry's newest against a single `$VER` derived from the family pin, so a **ts- or rust-only**
  patch makes that monitor red until the family moves. Pre-existing — a scoped cut already published to
  those registries without moving `ENGINE_PIN` — and not made worse here (a java-only patch is fine,
  since GitHub releases are checked per tag), but per-engine pins make the case likelier and it should
  move to a per-engine comparison next.

## 2026-08-25 — the gates that only ran at release time now run on `main` (released 2026-08-26 as 0.33.0)

- **candor-java's native/jar parity gate and candor-swift's release-configuration build moved off the
  release trigger.** Both are engine-repo changes (candor-java `ebe40af`, candor-swift `8c62b5a`); what
  lands here is the inventory and the ladder's side of it. A gate positioned after the irreversible step
  grades the release, it does not guard it: on v0.32.0 the parity gate correctly withheld two native
  binaries that reported an empty scan at exit 0, but only once v0.32.0 was public, and the repair cost a
  second family cut. Full moved/cannot-move verdict for every release-triggered check across all seven
  repos — three workflows, six checks — in `BACKLOG.md`, along with the falsification (PR #2 on
  candor-java reintroduced the defect; the parity step went red on both legs on a `pull_request` event).
- **`release-preflight` [10] gained the guard for free and its comment now says so.** [10] matches runs
  on the released commit by SHA, not by workflow name, so a `native` run on `main` means [10] already has
  to see a green native parity check on the very commit being cut, before the tag is pushed. It also now
  waits on `native`'s release-event run at the tail of a cut (~4 min); the comment previously named only
  candor-ts's `publish` and candor-swift's `release` as the workflows a tag starts. `release-verify.sh`
  is untouched and still resolves `candor-linux-x64` + `candor-macos-arm64` on the published release —
  the upload still happens on `release: published`, only the *proving* moved.

## 2026-08-25 — release tooling: the only cut it could express, and the notes it published (released 2026-08-25 as 0.32.1)

- **Front-door pins → 0.32.1.** `ENGINE_PIN`, both `adopt/` workflows and the two IDE pins now
  name the release carrying candor-java's native binaries, so `candor update` and Homebrew reach them
  rather than the jar fallback.

candor versions on three axes — the **spec** (a cross-engine contract), the **build id** (per engine),
and crate semver — and SPEC.md's *Versioning policy* says the family moves as a **ladder, not a lockstep
stamp**. `release-preflight.sh` [4] says the same in its own comment: *"a build id is PER-ENGINE by
design … demanding equality DESTROYS the information the build id exists to carry"*.

The scripts said the opposite. `release-verify.sh` demanded a v`$VER` release on **all seven** repos,
`max_version` = `$VER` on four crates and npm at `$VER`; preflight [3] demanded **all seven** cross-repo
pins at `$VER`, including two `candorTsVersion` pins and `candor-agents@v`; `release.sh` published four
crates, tagged npm and cut six GitHub releases unconditionally. Measured against a candor-java-only
0.32.1 tree, `release-verify` reported **19 failures** for a cut that was entirely correct.

That was tooling, not a ruling: candor-swift's and candor-agents' `## [0.29.1]` entries read, verbatim,
**"Family build bump only — no engine changes in this repo"** — two repos republished to say they had
not changed, written by hand only because an empty `## Unreleased` would otherwise have made `release.sh`
publish 0.29.0's notes under a 0.29.1 tag.

**`--only <repos>`** now names the cut set, on all four scripts (`bin/_release_set.sh` is the single
list they share, which is also the root fix for the drift preflight [8] exists to catch). Short forms
`java`/`ts`/`rust`/`swift`/`agents`/`spec`/`umbrella` are accepted; an unknown name and a valueless
`--only` are both **exit 2**, because the two failure modes of a set selector are "cut nothing while
reporting success" and "cut everything, chosen by a typo".

Scoped, the version-shaped checks follow the cut — [3]'s pins by **owner** (each names one engine's
version), [4]'s build constants, [6]'s crate deps, [7]'s java jar, [9]'s `## Unreleased`, [10]'s CI,
and every publish step. Family-wide claims stay family-wide: [1] the declared spec, [2] stale spec
strings, [5]/[5b] the changelogs, [8] the script repo lists, [12] the rung marker, and — deliberately —
**[11] four-way conformance**, because publishing one engine still asserts it agrees with the other
three at the floor, and a one-engine patch is exactly where a divergence gets introduced. Scoping that
would make the cheapest release the least checked.

Out-of-scope checks print `⊘` and are counted separately: a scoped `release-verify` never says "live
everywhere", it names the set, the number of questions it declined and the invocation that answers
them. The bare form is byte-for-byte what it was, which is what `release-audit.yml` runs weekly.

**WHAT A SCOPED CUT STILL CANNOT DO, and it is a real limit.** `bin/candor`'s `ENGINE_PIN` is **one
value for the whole family** — the java release tag, `cargo install --version`, `npx candor-ts@…` and
the swift tag all read it — so no value of it says "java 0.32.1, everything else 0.32.0". A subset cut
therefore publishes engine releases and moves the **per-engine** pins (adopt's `CANDOR_JAVA_VERSION`
and `candor-agents@v`, jbang's script-ref, the IDE plugins' `candorJavaVersion`/`candorTsVersion`) and
leaves the front door alone: `candor update` and Homebrew keep installing the family line until the
family moves. Making that expressible needs a per-engine pin in `bin/candor`, which is a change to the
FRONT DOOR rather than to the release scripts, and is left filed rather than smuggled in here.

`release-verify.sh` also gained `CANDOR_ROOT`, the fixture hook the other three release scripts have
had all along — it was the only one of the four that could not be run against anything but the live
sibling checkouts, so its pin-reading half (where the 0.24 failure lived: a pin naming a release that
did not exist) could only ever be exercised by publishing.

`bin/release-test.sh` gains **27 rows** (section 8) with the publish calls stubbed — `cargo`, `gh`,
`npx`, `npm` and `git push` shimmed on PATH, so `release.sh` runs its real sequence end to end and
nothing leaves the machine. That closes the gap this harness's own header records: *"the publish calls
themselves … cannot be exercised without either a dry-run mode or stubs, and neither exists yet"*.
Every scoped row is paired with a CONTROL proving the check still fails: java's version lagging, the
jar unbuilt, conformance red, and — family-wide — the step-7 `ENGINE_PIN` guard still refusing a
lagging pin and the crates still being published.

Four defects found while proving it, three of them in this work:

- **preflight [8] caught a phantom eighth repo that a COMMENT introduced.** [8] derives the verifier's
  repo list by grepping the quoted `repo:tag` strings out of `release-verify.sh`; a comment I wrote
  containing an example of that exact shape was read as a repo the verifier checks and the publisher
  does not. The check is a text derivation, so anything shaped like the text is part of the list.
- **the emptiness guard would have failed an agents-only cut for being correct.** "No pinned download
  URL" is a failure for a cut that owes an artifact (java, swift); candor-agents ships through
  `pipx install git+…@vX` and candor-rust/candor-ts through crates.io and npm, so an agents-only cut
  resolves nothing by design. A gate that fires on a correct state is one that gets waved through.
- **two of the new harness rows could not fail.** The stub `cargo` wrote to stderr, which `release.sh`
  redirects into a file — so "publishes no crate" and its family-wide control were both asserting over
  text that could never appear. Found by mutating the guard and watching the row stay green.
- **a row's own label executed.** `ok "…keeps its \`## Unreleased\`…"` — backticks inside a
  double-quoted string are live command substitution, which is [7c]'s defect class occurring inside the
  harness that gates it. The label printed with the filename deleted.

### …and an EMPTY `## Unreleased` published the PREVIOUS version's notes under the new tag

`_stage_changelogs.py` skips an empty `## Unreleased` — deliberately, so nothing ships unlabelled — so a
repo with nothing to say got no `## [VERSION]` heading. `release.sh` then fell through to *"the newest
non-empty section"*, which is the previous release's notes, published under the new tag and announced by
a yellow `•` at the end of a long release. The state that reaches it is the ordinary one: a repo with
nothing to say is exactly what a family BUILD BUMP is.

**Measured three times, and papered over each time.** candor-swift's and candor-agents' `## [0.29.1]`
entries read, verbatim, *"Family build bump only — no engine changes in this repo"*, and say in the entry
itself that they were hand-written only because an empty section would otherwise republish the previous
notes. candor-agents hit it again before the 0.32.0 cut, caught by a reviewer reading the script. And
after that cut all seven repos sat with an empty `## Unreleased`, so a family-wide 0.32.1 would have
published 0.32.0's notes under v0.32.1 in **six of them**. The workaround was known, performed by hand,
and undocumented anywhere a script could enforce it — which is the shape that gets skipped at the end of
a long day.

**The asymmetry decides the fix.** Publishing the wrong notes is silent and reaches users, permanently.
Refusing to publish is loud, reaches one operator mid-run, and costs a re-run — `release.sh` steps 1-3
skip whatever already exists. So the fall-through is gone rather than made less likely:

- **`bin/_release_notes.sh`** is now the one program that decides a release body, and it REFUSES rather
  than guesses. `release.sh` calls it; so does preflight, so the gate and the publisher cannot ask
  different questions. Its own header carries the reasoning.
- **The positional "newest section" arm survives for the umbrella alone** — this changelog is dated, not
  versioned, so its notes genuinely are its newest section — and it is fenced a second time: the selected
  heading must carry the stager's `(released … as $VER)` stamp. Without that fence the umbrella keeps the
  whole defect in its own spelling, which nothing had noticed. Naming one repo is an allowlist, and the
  right shape here only because its omissions fail by REFUSING.
- **A version heading with no body is refused too.** GitHub takes the body verbatim, so `## [0.32.1]` and
  nothing else publishes a release whose notes are one line — and for candor-spec a bodyless patch heading
  used to slide onto the floor section below and publish the floor's notes under a patch tag.
- **`release-stage.sh` now STUBS an empty section instead of skipping it**, opening `## [VERSION]` with a
  one-line *"build bump only — no changes recorded in this repo"* entry, and re-prints every stub it wrote
  under its summary because that sentence is a CLAIM and not a version number. The original concern is
  intact — nothing ships unlabelled — but it is answered with a label instead of with silence. The
  umbrella gets the same treatment in its dated spelling. `release-preflight.sh` [5b] remains the check
  that asks whether source moved without the changelog; a stub does not answer it.
- **`release-preflight.sh` [9b]** asserts the complement of [9]: [9] asks whether anything is stranded
  UNDER `## Unreleased`, and certified as clean the exact tree that mis-published. [9b] asks whether the
  version being cut has notes at all.

`bin/release-test.sh` gains **33 rows**. Twelve are MUST-REJECT and six MUST-ACCEPT; every one was pointed
at the pre-fix logic first, where all twelve reject rows went green and five published the literal stale
body, while all six accept rows still passed — which is what says the battery discriminates rather than
merely refuses. A refusal is additionally asserted to write **nothing** to stdout, because `gh release
create -F` reads the file it is handed whatever the exit code said.

One defect found while proving it, and it was in the harness rather than the scripts: **rows 1b staged a
different version into the SHARED fixture and left two repos dirty**, so groups 2 and 3 inherited them.
That was invisible while an empty section was silently skipped and surfaced the moment it was stubbed —
the hazard row 1b2 exists to record, in the rows immediately above it. They now work on their own copy.

## 2026-08-25 — the jar was written as the OTHER platform's branch, so it could never be a fallback

`candor update` fetched this platform's native binary and, on failure, printed
`✘ download failed` and stopped. The jar branch was the `else` for platforms with **no**
native asset, so it was unreachable on the two platforms that have one. At
`ENGINE_PIN=0.32.0` — a release that published the jar and neither native binary, because
the native workflow's parity gate correctly refused an image that reported an empty scan —
that meant `candor update` could not install the JVM engine at all on macOS-arm64 or
linux-x64, and still exited 0.

A native-asset 404 now falls back to the jar for the same tag: same engine, same version,
and it **says so** — that it is not the no-JVM install, that `java` must be on PATH, and it
warns when there is none. Silence there is the worse outcome of the two: a user who
believes they have a no-JVM install and does not finds out on a machine without a JDK.

Three things the fallback deliberately does not do:

- **It does not paper over a corrupt download.** The binary must pass `--version` before it
  is installed at all (`curl -f` only says the bytes arrived; a truncated or wrong-arch
  file arrives with a 200 and then fails to exec, and `run_java` prefers
  `~/.candor/bin/candor-java` over every later tier, so an unusable file installed there
  takes the engine down for every subsequent command). An asset that downloads and will not
  run is a **published, broken** asset — substituting the jar would hide that behind an
  install that looks healthy on every machine of that platform. It stops, names the
  artifact, installs and removes nothing, and prints the flag that takes the jar
  deliberately: `CANDOR_NO_NATIVE=1 candor update jvm`.
- **It does not leave a stale native binary in place.** One from an earlier pin outranks the
  jar in `run_java`, so a fallback that left it would report `$ENGINE_PIN` while every later
  command ran the old engine. Measured on a real 0.31.0 install, not assumed. It is removed
  (and said out loud) unless it is already at the pin.
- **It does not exit 0 on a total failure.** If both routes fail, both causes are named and
  the exit is 1 — an `✘` that scrolls past above a green `doctor` summary is exactly how a
  failed install gets read as a successful one in a script or a CI step.

The jar write also gained the `mkdir -p ~/.candor` it never had. Every jar *reader* (`run_java`,
`doctor`, the status dashboard) looks in `~/.candor`, but the only directory `update` created was
`$CANDOR_CACHE/bin` — the same place only when `CANDOR_CACHE` is unset. Measured: with `CANDOR_CACHE`
pointed elsewhere the fetch dies on `curl: (56) Failure writing output to destination`, so on those
machines the new fallback would have failed in the act of rescuing them.

`bin/candor.test.sh` gained 19 rows covering all four outcomes, network-free:
`CANDOR_JAVA_RELEASE_BASE` serves a fake release over `file://`. Two mutations confirm the
rows discriminate the behaviour rather than the seam — removing the fallback reddens only
the absent-asset and stale-binary rows, removing the `--version` proof reddens only the
unusable-asset ones.

## 2026-08-25 — ⟨0.32⟩ CUT: the floor moves to 0.32

Engines published at 0.32.0 (four rust crates on crates.io, candor-ts on npm with
provenance, GitHub releases for java/swift/agents/rust/ts and candor-spec v0.32).
The front-door pins move with them: `bin/candor` ENGINE_PIN, both adopt/ workflows,
the VS Code and JetBrains integration pins, and jbang's script-ref.

jbang's script-ref carried the tag AND the asset filename; bumping only the tag would
have pinned a URL that 404s. Both moved.

## 2026-08-25 — a night log is a dated record, not a shipped claim (released 2026-08-25 as 0.32.1)

`release-preflight.sh`'s stale-spec-string scan flagged two lines of
`NIGHT-2026-08-21.md`: the engine used that night, and the releases cut that night.
Both are TRUE and must stay true — a night log records what was measured when it was
written, and falsifying it to quiet a scan would destroy the record the file exists to be.

Marking the lines individually was the wrong unit: the file is historical by
construction, so the next night log trips the scan on its first line. `NIGHT-*.md` is
excluded as a class, at BOTH scan sites — the first attempt patched one, asserted a
single occurrence, and left the record neither marked nor excluded.

## 2026-08-25 — the identity is the PAIR, and the fix below reintroduced what it closed (released 2026-08-25 as 0.32.0)

- **⚠ THE SAME HIDE, BY THE OTHER AXIS, INTRODUCED BY THE COMMIT THAT CLOSED IT.** Yesterday's repair
  keyed `partialFingerprints.candorViolation` on the verdict row's `hash`, calling that "the answer".
  candor-ts's `hash` is `<package>#<local tail>` and ts's own commit documents it as NON-UNIQUE — 13
  collisions in one real project, five `handle` methods all keyed `src#handle`. ts's identity is the
  PAIR, `fn` + `hash`. Measured on a three-row verdict: two DISTINCT violations came out with one
  fingerprint, so GitHub shows one alert and the second never surfaces — the precise scenario the SPEC
  clause this action cites describes.

  **And the location was fabricated, not merely shared.** The `by_hash` index was last-one-wins, the one
  shape the docstring ten lines above it explains is worse than useless here, and which it had fixed for
  `by_fn` only: the first row was rendered at the SECOND unit's file. A SARIF alert pointing at the wrong
  file is a fabricated location, not a missing one.

  **The output sweep did not fire, and its blind spot is the general lesson.** It re-keys a tie only when
  the rows sit at DIFFERENT locations — sound only while those locations are the rows' OWN. Both rows
  carried the same BORROWED loc, so the sweep read two distinct findings as one finding listed twice and
  said nothing: the check that exists to catch the hide was blinded by the same defect it was checking
  for. It now also fires when tied rows SAY DIFFERENT THINGS, whatever their locations agree on.

  The fix is the pair, on both halves. The join resolves (`fn`, `hash`) first; failing that a `hash` the
  report holds exactly ONE entry for, which serves a row spelling the name differently; and a COLLIDED
  hash is WITHHELD exactly as a collided name already was, so an unmatched row gets no decoration rather
  than the last-indexed sibling's. The key is the pair too. The cost is churn — a rename re-opens an
  alert — which is the direction to be wrong in: a churned alert is visible and a hidden one is not.
  Eight rows in `test-candor-sarif.sh` (45 assertions), four of which fail against yesterday's action,
  including both over-charge controls: one finding listed twice must still collapse to one alert, and
  must still do it SILENTLY, or the new disclosure fires on every re-run and stops being read.

## 2026-08-24 — ⟨0.32⟩: the SARIF surface stops hiding one finding behind another (released 2026-08-25 as 0.32.0)

- **⚠ THE PR-NATIVE SARIF ACTION FINGERPRINTED ON THE NAME, AND SPEC §2 NAMES IT.** ⟨0.32⟩'s hash-join
  clause ends "a consumer that fingerprints on name alone (candor's own SARIF action did) silently hides
  one finding behind another" — written in the PAST TENSE for a repair that had not happened.
  `integrations/github/candor-sarif` keyed `partialFingerprints.candorViolation` on `fn|rule|effects`, so
  two units that differ only by package — or an inherent method and a trait implementation of the same
  name inside ONE report — produced the identical fingerprint and GitHub's code-scanning dedup collapsed
  them into a single alert.

  This is a silent hide DOWNSTREAM of a red gate, which is why it survived: the check still fails, the
  reviewer is shown one finding, fixes it, and the second violation is never surfaced at all. The gate
  being right does not make the surface right.

  The fix is the same join the spec requires. A verdict row's own `hash` is the identity (SUPERSEDED the
  next day — the identity is the PAIR `fn` + `hash`, because `hash` alone is not unique either; see the
  entry above, which this one's commit is what introduced); failing that,
  the report entry's `hash` when the name resolves to exactly ONE entry; failing that, the row's `loc`;
  and the one case nothing can separate — an ambiguous name with no `hash` and no `loc` anywhere — is
  DISCLOSED on stderr rather than passed off as a fingerprint. A final sweep over the OUTPUT re-keys any
  two results that still tie at different locations, because a multi-report verdict handed the report for
  one member can resolve two rows to the single entry it can see.

  **It degrades safely, deliberately, because the field it wants is not emitted everywhere yet.**
  ⟨0.32⟩ requires a verdict row to carry enough identity to tell two units apart. **All four engines emit
  `hash` on verdict rows as of ⟨0.32⟩** (pinned four-way by conformance PART 68); the degradation below is
  kept for reports produced by an OLDER engine or by hand, which §3.1 says this action must serve. Every rung above works today with no engine change, and a row
  carrying a `hash` that matches nothing in the report is not a crash and does not silently borrow a
  name-matched entry's location.

  **The same borrowing was in the decoration, not only the fingerprint.** The `fn -> loc` and
  `fn -> effects` indexes were last-one-wins, so a violation on one unit could be rendered at a SIBLING'S
  location — a fabricated location, which is worse than an absent one. An ambiguous name now resolves to
  nothing and the decoration is withheld.

  **⚠ CONSEQUENCE FOR EXISTING USERS: dismissed alerts may re-open.** GitHub tracks a code-scanning alert
  by its fingerprint, so changing the fingerprint makes every current alert look new — a dismissal or a
  "fixed" state recorded against the old key does not carry over, and a re-triage pass is expected on the
  first run after this upgrade. There is no way to change the key and keep the history; the alternative is
  keeping a key that hides real findings. Pinned by six rows in `test-candor-sarif.sh`, five of which fail
  against the previous action — including the OVER-CHARGE CONTROL, one finding listed twice, which must
  still collapse (a tool that answers "distinct" there churns every alert on every run and passes a naive
  no-collisions assertion perfectly).

- **⟨0.32⟩ UPGRADE ORDER, for anyone running `adopt/` or their own two-step pipeline: POLICY FIRST, ENGINE
  SECOND.** ⟨0.32⟩ is not additive. If your CI scans in one step and gates the report in a later step:
  FIRST, while still on 0.31, add your policy to the SCAN step (`--policy <file>` / `CANDOR_POLICY`) — the
  same policy the gate step uses; THEN bump the engine pin. Upgrading the engine first makes `gate --report`
  exit 2 over any report produced without a policy on a tree with tests, build scripts, `.d.ts` files or a
  `dist/`, INCLUDING reports archived before the upgrade, which no consumer can repair — they have to be
  re-produced with the policy. The full note, its measurement and the candor-ts one-step caveat are in
  [candor-spec's changelog](https://github.com/tombaldwin/candor-spec/blob/main/CHANGELOG.md).

  **`adopt/candor.yml` needs no change and that was checked, not assumed:** it sets `CANDOR_POLICY:
  arch.policy` on the scan step itself, so it is already a one-step-with-policy pipeline. The hazard is
  for hand-rolled workflows that archive `candor-report.json` in one job and gate it in another.

## 2026-08-20 — ⟨0.31⟩ CUT: the floor moves to 0.31

- **`ci-watch`: "no run at HEAD" cannot fire before GitHub has created the run.** There is a window of
  seconds after a push where the commit is on the remote and no run exists yet. That was reported as a
  hard failure, so `--wait` returned instead of waiting and the summary went red over a healthy push —
  hit twice in one session. Commit age is the proxy, since push time is not observable from here. Outside
  the window the old verdict stands unchanged: a workflow that genuinely never ran is exactly what the
  check exists for, and staying quiet about that would trade a false red for a false green.

- **`ci-watch`: one row per workflow, the newest.** `gh run list --commit` returns EVERY run at that sha,
  and a workflow with a concurrency group leaves superseded ones behind — a re-run, or a dispatch firing
  while another is queued, cancels the older and both come back. The cancelled one read as a hard failure,
  so the script stayed RED at that HEAD however many green runs followed, and `--wait` returned
  immediately because a red row is not waited out. Measured on candor-spec's conformance after a re-run.

  The old `sort -u` made it worse than arbitrary: it sorted rows ALPHABETICALLY, so which duplicate
  survived had nothing to do with which was current. A superseded run is not evidence about anything.
  Calibrated three ways — a newer failure still beats an older success, a cancelled run no longer masks a
  newer success, and two distinct workflows are not collapsed.

- **`probe.sh --concluded <marker>`: did it FINISH, or die before its own verdict?** A long gate prints
  rows as it goes and its verdict at the end. If it dies in the middle you see rows plus a non-zero
  exit — which is exactly what a real failure looks like. The only difference is a line that is not
  there, and an absent line is the hardest thing to notice. `release-preflight` did this for an entire
  release cycle: it aborted at its final check on an unbound variable, after every other check had
  printed, and had never once shown `OK` while its output was being quoted as a verdict.

  Non-zero WITH the marker is a real failure and the subject's exit passes through. Non-zero WITHOUT it
  exits 4 — deliberately outside the range any subject uses — and says the output is a report about the
  command, not a verdict about the thing it checks.

  Five more wrong measurements are recorded in the header, all from one night, and the pattern across
  them is sharper than any single one: **every one was caught by something downstream contradicting it,
  never by re-reading what had been run.** The list now stands at ten.

- **Corpus oracle [6]: a seeded violation in real code is REPORTED.** Every other oracle asks whether a
  report contradicts itself. None asked the question that matters most — *if a real project performed a
  denied effect, would this engine say so?* A corpus round that reports nothing is perfectly consistent
  with an engine that reports nothing.

  So a real crate is copied, one function performing a denied effect is appended, and the gate must name
  it. The control is the same tree unseeded, and it does two jobs: it catches an engine that charges
  everything, and it catches a probe matching a name that was already present. The rust arm discriminates
  on the VERDICT, not just on a name — regex under `deny Net` is exit 0 unseeded and exit 1 seeded.

  Verified across all four engines at 0.31.0 before this was written (rust into regex, ts into zod, swift
  into swift-argument-parser, java into a compiled class); rust and ts seed cheaply from trees already
  cloned, so those run every round.

- **Corpus oracle [5]: chaining a dep report may only ADD.** §2 says a consumer that chains a
  dependency's report inherits its effects, so for any function in both the plain and chained scans the
  chained effect set is a superset. A function that LOSES an effect when more information arrives is the
  cardinal sin with extra steps. Conformance pins this on fixtures; this asks it of a real dependency
  graph — regex's seven member reports chained into ripgrep move 38 of 458 shared functions.

  That count is also the oracle's own non-vacuity signal and is checked: a run where chaining changes
  nothing is REFUSED rather than passed, because it would prove the property over an empty set. Its
  loader unions across member reports instead of overwriting — found while calibrating, where stripping
  an effect from one file produced no detection because an intact copy in a later file replaced it. An
  oracle whose failure arm cannot be demonstrated is not an oracle, and this one was one `=` away from
  silently under-reporting the thing it exists to catch.

- **The corpus grows by four trees, each for a shape the set lacked.** `tokio` is a large cargo
  workspace producing ten member reports — the §3.1 ordering break ⟨0.31⟩ fixed needs one invocation
  producing SEVERAL reports for the gate route to re-merge, and ripgrep was the only tree here with that
  shape at all. `hyper` is async Net-heavy and a single-crate counterweight. `execa` exists to run
  child processes, giving the densest `Exec` surface available where every other ts entry is Net- or
  pure-shaped. `swift-nio` has many targets against alamofire's one. A corpus that stops growing stops
  finding things: the previous twelve had run clean for several rounds.

- **The VS Code extension's own version tracks its server pin.** Its gate requires `version` and
  `candorTsVersion` to agree at major.minor — an extension published as 0.30.x that bundles the 0.31
  server tells a user the wrong thing about what they installed. Bumping the pin without the version
  turned that gate red, which is the gate working.

- **The cross-repo pins move to 0.31.0, after the releases exist.** `ENGINE_PIN`, `adopt/`'s java and
  agents pins, and the vscode + jetbrains pins all name published artifacts, so they move only once those
  artifacts resolve — 0.24 shipped a jbang pin to a release that did not exist, and the string said the
  right thing the whole time. Each was resolved before being written: the jar URL returns 200, the agents
  tag exists and is not a draft, `candor-ts@0.31.0` is on npm, and all four crates list 0.31.0.

- **`release-preflight [12]` was aborting the script rather than passing it.** The check's messages wrote
  `⟨0.$MAXRUNG⟩`, and in a UTF-8 locale bash takes the `⟩` bytes as part of the variable NAME — so it
  looked up an unset `MAXRUNG⟩` and `set -u` killed the run at the last check, after everything above had
  printed and before the summary could. Every preflight this cycle returned a failure code with some ✘
  lines above it, which reads exactly like "those checks failed and the rest passed". It was not a verdict
  at all: `release-preflight: OK` had never once been printed. **A gate that dies one line before its
  conclusion is indistinguishable from a gate that concluded badly, except for a line that is not there.**
  The check had been "calibrated" against a standalone re-implementation of its own logic, which agreed
  with itself perfectly — the anti-pattern `ci-watch.sh` warns about in its own header.

The rung's two halves ship together and differ in kind, which the spec now says out loud rather than
leaving a reader to infer. `netPartners` (§2, §3.1) is **additive** — a new optional key, absent unless an
ambient `net-partner` declaration actually moved a classification. The fourth exit-2 cause (§3.3, an
UNEVALUABLE TARGET) is **not**: a target that exists and holds no file the engine can read was a clean
pass on one engine and is a refusal on all four, so a green that came from a typo'd CI path becomes an
exit 2. That is the direction the change exists to fix, and it is still a verdict that moves — an upgrade
is a decision, not a drop-in.

`UMBRELLA_VERSION` moves to 0.31.0 with the engines. `ENGINE_PIN`, `adopt/`, jbang and the editor
extension pins move AFTER the releases exist, because they name download URLs that do not yet.

## 2026-08-20 — the release ladder, made faster by measuring it

- **The corpus round runs on a schedule now, and refuses a partial one.** `bin/corpus.sh` has found
  defects no other gate could and ran in no workflow at all — it was something someone remembered to
  type. The most recent was a §3.1 route-equality break on ripgrep, which nothing else could see:
  `gate-equivalence` runs over candor's own crates and conformance's fixtures are single-package, so it
  took a cargo workspace nobody wrote for us. Weekly on macOS, because ubuntu has no swift toolchain and
  a three-engine run printed the same summary as a four-engine one — ⟨0.26⟩'s partial manifest, worse
  than an absent one because the reader cannot tell. The roster is printed every run and
  `CORPUS_REQUIRE_ALL=1` turns an absence into a refusal rather than trusting it to be read. A MONITOR,
  not a gate: it does not run on push and cannot block anything, because a corpus finding is a candidate
  cardinal sin someone traces to ground truth, and one has been wrong before.

  **Its first run failed, in the check itself, which is the argument for dispatching rather than trusting
  a schedule.** The roster looked for `scan.mjs` on disk, found it, and reported `present: rust java ts
  swift` — while every ts scan returned rc=1, because nothing had installed the TypeScript compiler the
  engine imports. `CORPUS_REQUIRE_ALL=1` certified full coverage over an engine that could not run one
  target: the exact false assurance the flag exists to prevent, produced by the flag. Each engine is
  ASKED `--version` now — the cheapest question that exercises the real entry point, since it parses
  args, loads every module and answers — and the dependency install lives in the script rather than the
  workflow, the way `conformance/run.sh` does it, so CI, a fresh clone and a human all work. Verified
  green end to end: four engines, 43 reports, all four oracles.

- **`ci-watch`: a failure on an earlier commit is no longer erased by a quiet one on top.** Every check
  in it asked only about HEAD, so a workflow that failed on commit N went invisible the moment a commit
  N+1 landed that its path filter ignores — HEAD legitimately needs no run, the repo prints "no run
  expected ✔", and the red leaves the summary while still being the newest thing that workflow has to
  say. Noticed on a GREEN run: candor's row read "no run expected" directly after a push that did change
  `bin/`, because HEAD was a CHANGELOG-only commit on top of it. That run had passed; nothing would have
  said so if it had not. The newest run of each workflow on main is now checked too, reported only when
  it is not at HEAD so no run gets two verdicts. It also surfaces SCHEDULED workflows, whose failures
  this could never see before — they only ever run on older commits. Calibrated with a `stale-red` fault
  hook, alongside the existing `drop-row`.

- **`wf-expected`: `paths-ignore` was read as a malformed `paths`, making candor-spec a standing false
  red.** The key lookup used `startswith`, so `paths-ignore` matched `paths`, choked on the leftover
  `-ignore`, and marked the workflow unparseable — which fails closed to "required" and reported NO RUN
  AT HEAD on every push, with a real green run sitting beside it. Keys match exactly now, longest first,
  and `paths-ignore` is understood on its own terms: the inverse of `paths`, so a run is skipped only
  when every changed file matches and one unmatched file still demands it.
- **`changelog-lag`: exactly one `## Unreleased` per file.** `release-stage.sh` renames the first, so a
  file holding more ships work still labelled unreleased. candor-rust had three, candor-java and
  candor-swift two each; nothing was checking, and all three would have been cut that way. Scoped to the
  region above the first released version, because flagging settled history is how a check stops being
  read.

- **`release-preflight [12]`: a cut is refused while `SPEC.md` describes a rung above its own version.**
  ⟨0.31⟩ was built four-way and held because one half is non-additive — candor-rust's unevaluable-target
  refusal turns an exit 0 into an exit 2. A routine rust publish would have shipped that flip under a
  floor whose §3.3 enumerates three exit-2 causes, and nothing here would have objected: conformance
  green, CI green, changelogs staged. Every check was asking whether the tree is internally consistent;
  none asked whether it has outgrown the version it declares. Every clause carries a rung marker, so the
  highest marker above the declared `Version` is exactly that condition. It takes no version argument and
  so fires in health mode too — the hold was being carried by a paragraph in `BACKLOG.md`.
- **`ci-watch`: PENDING is its own verdict, and `--wait` polls for the answer.** An in-progress run set
  the failure code, so a healthy four-second-old run printed the same summary as a failure and every use
  against a fresh push meant re-running by hand. Pending is counted separately now and exits 2, so
  `ci-watch || fail` still fails while a caller can tell "not yet answered" from "answered badly". A
  STALLED run stays red, or `--wait` would sit out its own deadline instead of firing the alarm it exists
  for. `--wait` re-execs the snapshot so the waiting and snapshot paths cannot drift, and on expiry it
  prints the snapshot and exits 2: the deadline bounds how long it waits, never what it concludes.

The 0.30.0 cut took **30 minutes wall-clock** (00:42 → 01:12). Two items were 23 of them, and neither
was doing any work that had not already been done.

- **`release-preflight [11]`: the pin bump paid for the whole four-way suite — 11 minutes.** Step 6
  rewrites `integrations/vscode/package.json`, `integrations/jetbrains/gradle.properties` and sometimes
  the release scripts themselves; none were on the conformance-reuse licence, so re-entering `release.sh`
  for step 7 ran the entire suite again. The suite reads none of them — its only `integrations/`
  references are prose about a doc, and it never invokes anything in `bin/`. Now licensed, named
  explicitly rather than licensing `^bin/` or `^integrations/` wholesale, because an unlisted path only
  ever costs a wasted run: the short list is the conservative one. `^conformance/` still overrides every
  licence.
- **CI workflow files were suite input to the licence, and are not.** The suite runs local binaries
  against local fixtures and reads nothing under `.github/` (zero references in run.sh or any generator).
  Whether CI is healthy is `[10]`'s question, asked against the live API. Left unlicensed, a workflow
  edit in any of seven repos bought a full four-way run — the publish-workflow fix below did exactly
  that, ten minutes, while the fix was being measured.
- **candor-ts's `publish.yml` re-ran the full battery over bytes ci.yml had just tested — 12 minutes**,
  on the critical path, since the pin bump waits for npm. Now skipped when a successful ci.yml run exists
  for the same SHA, and run in every other case. (See candor-ts's changelog.)

Together these should take the next cut from ~30 minutes to under 10.

## 2026-08-20 — ⟨0.30⟩ RELEASED; the cross-repo pins move to 0.30.0

- **The floor is 0.30, build 0.30.0.** Four crates on crates.io, `candor-ts@0.30.0` on npm with OIDC
  provenance, GitHub releases across all six engine repos, and the spec at `v0.30`.
- **ENGINE_PIN 0.29.1 → 0.30.0**, with it `adopt/candor.yml`, `adopt/candor-digest.yml`, the VS Code and
  JetBrains plugin pins and candor-java's jbang catalog. They move only AFTER the artifacts exist —
  preflight `[3]` gates that ordering, and it is the check that caught the pin lagging at 0.18.0 through
  0.23.1, shipping 0.18 engines under a 0.23 umbrella.
- **`release.sh`'s npm wait was 10 minutes against a publish that takes 10-15.** `publish.yml` runs the
  full battery before publishing; its last four successful runs took 11, 11, 10 and 15 minutes, so the
  budget lost that race most times and reported a healthy cut as a failure — measured on this one, which
  published normally in 12m. Now 25 minutes. A wait must be sized to the work it waits on.

## 2026-08-19 — ⟨0.30⟩ built four-way, and a review panel found seven blockers in it

- **UMBRELLA_VERSION → 0.30.0** (the brew formula / `--version` row). `ENGINE_PIN` deliberately stays at
  0.29.1: it names a PUBLISHED release line and moves only once 0.30.0 artifacts exist — preflight [3]
  gates that ordering, and it is the check that caught the pin lagging at 0.18.0 through 0.23.1.

- **…and its first real firing was wrong in the other direction.** With the parse repaired, the alarm
  immediately called candor's `shell-lint` STALLED at 55s. Its median is 18s (measured: 16 16 16 17 17 17
  18 18 22 62 77 100), so `3x median` is 54s — a normal run trips it before the runner has finished
  installing shellcheck. A multiplier alone cannot express *stuck* for a job whose whole life is shorter
  than its own startup variance, so the threshold is now `factor x median` **or** `STALL_FLOOR` (300s),
  whichever is larger. The cases this exists for are untouched: the real 3h45m hang against a 10m median
  clears 30m by 7×, and the same short job genuinely stuck at 400s is still caught. Both rows are in
  `--selftest`. Sub-minute durations now print as seconds — `0m elapsed against a 0m median` is what made
  the false alarm read as nonsense rather than as the short-job case it was.

- **The first STALLED the alarm ever reported was real, and it was ours.** `shell-lint` sat 30 minutes
  in `apt-get install shellcheck` — on a job whose successful runs take 16-22 seconds — and the
  `timeout-minutes` added hours earlier killed it, which is the deadline working and also half an hour
  spent learning that. `ubuntu-latest` already ships shellcheck, so the install is now a fallback rather
  than the normal route, the job's deadline is 10 minutes instead of 30, and every remaining network
  install across candor-rust and candor-swift carries a 5-minute **step** deadline: a job-level clock
  bounds a hang at the job's whole budget, and the fetch is the part that hangs.

- **`bin/wf-expected.py` — and the third thing wrong with `ci-watch.sh`: it printed OK over a row that
  said "verify before trusting".** For a docs-only commit the umbrella repo has no run at HEAD, and the
  script said so and then declared the fleet green. The row was honest about not knowing; the verdict was
  not — a fail-open in the one script whose thesis is that a summary must never be greener than its rows.
  The two readings behind those words are "this commit matched no path filter", which is fine, and "a
  workflow that should have run did not", which blocks a release. Neither needs GitHub to answer: the
  workflow files declare their own triggers. This reads them against the commit's changed files and says
  which runs are REQUIRED; `ci-watch.sh` now reds on a required-and-absent run — including the subtler
  case where *other* rows are present, which is the shape that once let a green `realworld-oracle` stand
  in for a red `ci`. Its first two answers were false reds (`publish.yml` and `release.yml`, both
  `on: push: tags`, read as "every push"), so tag and branch filters are handled and both shapes are
  selftest rows. 11 rows, one shared classifier — the selftest had started out re-implementing the
  cascade it was meant to check, which is the mistake being fixed one entry above. `CI_WATCH_FAULT=drop-row`
  drops a real row and the arm goes red, so the alarm has been seen to fire.

- **`ci-watch.sh`'s stall alarm was dead on arrival, and its own selftest could not see it.** Minutes
  after the script landed, a live run showed `0m elapsed` against a run that had started eight minutes
  earlier. `read` collapses consecutive IFS *whitespace* delimiters and tab is whitespace; an
  `in_progress` run carries `conclusion: ""`, which jq's `//` does not replace, so the row arrived with
  two adjacent tabs, they collapsed, `createdAt` fell out of the row, the unparseable date hit a
  `|| echo "$now"` fallback, and elapsed was **0 for every run, always**. The STALLED branch was
  unreachable, and nothing about the output looked wrong. The selftest passed throughout because it
  called `is_stalled()` directly — a copy of the instrument rather than the instrument. Fixed on both
  halves (a unit separator that cannot collapse, and a conclusion never emitted empty), the fallback now
  reports an unreadable start time instead of implying health, and the selftest drives the parse and the
  jq emission. The new arm was run against the old format and fails there.

- **verify-local runs the engines concurrently, and asks changelog-lag before the push.** Measured per
  step: candor-ts `node test.mjs` 298s against 30s/29s/25s/3s for cargo test, gradle, swift and clippy —
  sequential, 77% of the wall clock was one step with four idle engines behind it. Now 306s instead of
  385s, bounded by the slowest engine rather than their sum. And `changelog-lag` (release-preflight
  `[5b]`, ~1 second) is asked here rather than only at preflight: it first spoke tonight *after* CI had
  gone green on six repos, so one missing paragraph cost another commit and another ~19-minute round.

- **…and its ts arm invented a contract, then died on it.** Its first real run reported
  `bin failed: ./verify.mjs`. That bin is present, loads, and works — it takes verbs, so `--version`
  prints a usage error and exits 2. The check had demanded a flag the code never promised, and a red
  nobody can act on is how a real red later gets waved through. The defect this arm exists for is a file
  omitted from `files`, which surfaces as `ERR_MODULE_NOT_FOUND` at startup, so that is what it looks
  for now, on any exit code — verified by hiding `scratch.mjs` in the packed tarball and watching it
  fire. Second bug in the same six lines: `out=$(node …)` under `set -e` killed the step outright,
  because a non-zero exit is data here rather than a failure.

- **verify-local now runs BOTH of candor-rust's clippy legs — it had been running one.** candor-rust pins
  `nightly-2026-06-14` in `rust-toolchain`, so a bare `cargo clippy` runs that nightly, while CI runs the
  pinned nightly over the workspace AND `cargo +stable clippy` over the four stable crates. Different lint
  sets, and the pinned nightly is the OLDER of the two (0.1.98 June vs stable 1.97.1 July). Running only
  the nightly leg passed twice on code CI's stable leg rejected — `unnecessary_map_or`, then
  `collapsible_if` + `manual_contains` — costing a CI round each time.

  **The first diagnosis, written here as fact, was wrong.** I recorded it as a toolchain-AGE gap the
  script could not close by construction. `rustup update stable` answered *"unchanged"*, which ruled that
  out and exposed a MISSING COMMAND — exactly the gap this script exists to close. Calibrated: with the
  rejected shape restored, `clippy (+stable)` fails and `clippy (nightly)` passes.

- **`bin/verify-local.sh` — run what CI runs, before pushing.** `cargo test --workspace` passed twice on
  candor-rust while `cargo clippy --all-targets -- -D warnings` — which is what CI actually runs — failed,
  once on a duplicated `#[allow]` and once on a doc comment left on a `thread_local!`. Both times "the
  suite is green" was true and useless, and the second happened after the first because the lesson lived
  in my head rather than in a command. Each engine's real gate is a different command per language, kept
  in that repo's workflow, and nothing local ran the union; this does. It mirrors CI exactly and does not
  exceed it — no `cargo fmt --check`, because a local gate stricter than CI trains you to ignore it. The
  ts arm executes every declared bin out of a real `npm pack` tarball, which is the only thing that sees
  what a consumer receives.

- **release-preflight [7c] — no commit message in the release range shows shell-substitution damage.**
  Backticks inside a double-quoted commit message are live command substitution; four commit messages
  today were written with build or test output spliced into them where filenames should have been. The
  fix is `git commit -F -` with a quoted heredoc, and this is the check that says when it was not used.
  Narrowed after a false positive on a message that correctly *describes* an earlier corruption.

- **A standing internal-consistency oracle, `bin/selfconsistent.py`.** Every other oracle compares a
  report against something else — another engine, another run, the runtime. This one needs no ground
  truth, so it runs over every report on disk: a `hosts`/`cmds`/`paths`/`tables` literal without its
  effect, `unknownWhy` without Unknown, `direct` ⊄ `inferred`, `analyzed.count` smaller than the
  functions reported from it. `--selftest` builds a report violating each rule and asserts it fires
  (7/7), because a clean sweep from an uncalibrated instrument is the cardinal sin wearing an oracle's
  hat. Swept 2,142 reports across all four engines: zero engine-produced violations.

- **BACKLOG: the green-gate-over-unread-code item is now measured rather than filed.** `deny Net` over
  `axios` exits 0 while the peek names 37 functions it has concluded perform Net; the advised remedy
  (`add deny Net Unknown`) works on axios and node-fetch and FAILS on execa, whose report has zero
  functions — a policy ranges over the analyzed set, so an empty set satisfies every policy vacuously.
  Of 85 packages drawn, 38 have code and 7 sit in that shape, every one effect-purposed. Rust is clean
  here (it scopes to the file tree, not a build-derived program), which is what narrowed the fix.

- **⟨0.30⟩ is built in all four engines and conformance-pinned, and NOT released.** See candor-spec's
  changelog for the rung. A four-lens adversarial review then found seven blockers in it — including a
  `pure` policy silently disarming the rung four-way, an unreadable multi-release override claiming to
  have been read, and the advisory verbs still certifying what the gate now refuses — all fixed, each
  pinned by a conformance arm that was falsified before it was trusted.

## 2026-08-18 — ⟨0.29⟩ / 0.29.1 PUBLISHED, and the npm wait earned itself on its first run

- **Pins → 0.29.1**, after the artifacts they name existed: `ENGINE_PIN`, `adopt/`'s java and agents
  pins, the vscode/jetbrains `candorTsVersion`/`candorJavaVersion`, and candor-java's jbang
  `script-ref`. The jar URL was RESOLVED first (HTTP 200, 1142085 bytes, byte-matching the release
  asset) — a pin naming a URL is not the URL existing.
- **The step-6 npm wait STOPPED the release, correctly.** Added this morning after 0.29.0's pin bump
  raced npm propagation and produced two CI failure emails, it refused to hand over the pin-bump step
  until `candor-ts@0.29.1` was resolvable — and it fired, because `publish.yml` runs the full test
  battery ("a broken build must not reach npm") before publishing, which outlasts the 10-minute budget.
  **The guard was right and its timeout is wrong**: it treated a slow-but-healthy publish as a failure.
  Worth raising to ~20 minutes, or better, keying the wait on the `publish` workflow's own completion
  rather than a fixed clock.

## 2026-08-18 — 0.29.1 staged (a WITHIN-SPEC patch)

- **Build versions → 0.29.1 across the family; the FLOOR stays 0.29.** `SPEC.md` is byte-identical since
  `v0.29`, so nothing in this cut moves a contract — every fix restores conformance to a clause that
  already existed (§3.1 route equality, the propagation invariant, §1's `Env`, the could-not-form-a-key
  rule). `release-stage.sh` deliberately leaves the spec DECLARATIONS alone.
- **candor-swift and candor-agents ship hand-written 0.29.1 sections.** An EMPTY `## Unreleased` is left
  alone by the stager, and `release.sh` then falls through to "the newest non-empty section" — which
  would have published two v0.29.1 releases whose notes describe 0.29.0. Caught by a pre-release
  reviewer; no gate in the ladder catches it today, which is worth fixing in the machinery.

## 2026-08-18 — the Stop hook stops paying for turns that changed nothing

**REVIEWED, and the guard was not safe as first shipped.** A Fable reviewer constructed six wrong-skip
scenarios and reproduced five — two of them categorical, needing no exotic filesystem, just a documented
configuration. All five are closed and pinned by rows; none was covered by the guard's original rows,
which only ever tested an mtime-advancing edit with the tree env var set.

- **The analysed tree was not watched when it was not NAMED.** `candor-review-source.sh` defaults its
  scan root to `.` and the README documents that, so a legal wiring left the guard watching nothing the
  engine reads — and it never self-corrected, because no watched input ever moved again: a PERMANENT
  silent miss, not a one-turn one. The guard now refuses to skip unless `CANDOR_CLASSES`/`CANDOR_SRC`
  names the tree. (The JVM path was protected only by accident: `candor-review.sh` hard-requires
  `CANDOR_CLASSES` and exits 2, which never stamps.)
- **A policy reached through `.candor/config` was invisible** — the checked-in wiring SPEC §3.4
  recommends, in which `CANDOR_POLICY` is never set. Both the config and the policy it names are inputs now.
- **A same-size, same-mtime content change was invisible**: the signature was file-count + `du -sk`, and
  KB rounding hid a rewrite. Not exotic — Gradle's build cache restores outputs with NORMALIZED CONSTANT
  timestamps by design, and `rsync -a` preserves them. Now a CRC over the bytes (tens of ms against a
  3.3s scan).
- **A future-dated stamp disabled the `-newer` test permanently**, so a clock stepping back (NTP, a VM
  resume, an NFS server whose clock leads) silently switched the guard off. A stamp dated after now is refused.
- **`candor update` swapping the jar under an unchanged `CANDOR_CMD` string** changed nothing watched.
  Engine files named in the command are inputs now.

- **The turn boundary was wrong for a human message with ARRAY content** (a pasted image), which is not
  a tool_result and IS a turn boundary. The boundary fell back to the previous turn and reported its
  edits as this turn's — confidently, because an older string message kept `found=true` and suppressed
  the full-file fallback. The test is now "a user entry carrying no tool_result block". And with no
  boundary anywhere the answer is `null` ("couldn't determine"), not every edit in the session.


From a field report (2,259 classes / 15MB of bytecode, a 4.9MB baseline): the Stop hook fires at
the END OF EVERY TURN, including turns that only write a reply, and cost ~3.5s each — of which **3.30s is
the scan**. Not JVM startup (0.10s), not jq (0.10s). Over a long session that is the difference between a
feedback loop you keep and one you turn off.

- **`stop-hook.sh` skips the scan when nothing the verdict depends on has moved** — the analysed tree, the
  policy, the baseline, the engine command, the review script. If none changed since the last run that
  PASSED, the verdict cannot have changed either. The stamp is written ONLY on rc=0, so a failing gate
  keeps failing every turn until it is dealt with; that is the property that makes the guard safe to leave
  on. Any uncertainty — no stamp, a changed signature, an input that moved — RUNS, because a wrong skip is
  a silent miss. `CANDOR_HOOK_SKIP=0` turns it off. **Both traps the reporter hit are avoided and written
  into the header**: it does not key on `git status --porcelain` (which prints status letters and paths,
  never CONTENT, so re-editing an already-dirty file leaves the signature identical and the gate silently
  never re-runs), and it compares against the STAMP FILE rather than the classes DIRECTORY (whose mtime
  only moves when an entry is added or removed, making `find -newer <dir>` true essentially always).
  Nine rows in `test-stop-hook.sh` lock the safety chain: block → no stamp → keeps re-running → stamps
  only after a turn actually passes.

- **The transcript scan is bounded.** `log_activity` slurped the WHOLE transcript to find the last human
  message — O(session), growing all day, on a hook that runs every turn. It now reads a tail window
  (`CANDOR_HOOK_TRANSCRIPT_TAIL`, default 2000 lines) and falls back to the full file when the window did
  not contain the turn boundary. The fallback is not optional: measured on a 3,000-edit turn the window
  alone reported 2,000 files instead of 3,000 — a wrong boundary, silently. On a 15MB transcript:
  **170ms → 26ms**, and now constant with session length.

- **The stdin contract is documented.** The script already read stdin once, first, into `$input` — that
  part was confirmed rather than changed. What was missing is the warning for WRAPPER authors: stdin is a
  stream, so anything a wrapper runs before the hook (a `./gradlew` call, in the report) drains it, and
  the hook then sees no session id and no transcript. The header now says so and gives the fix.

## 2026-08-18 — the corpus round that found a cardinal-sin-class defect in the REFERENCE engine

- **`bin/monotone.sh` — the MONOTONICITY oracle: resolving more must never certify more.** Scan a TS
  package with `node_modules` absent, install its dependencies, scan again, and compare FUNCTION BY
  FUNCTION. `Unknown → a concrete effect` is refinement; `Unknown → nothing`, or a function vanishing
  from the report, is a candidate silent certification. It exists because candor-ts's shadow guard
  treated `import { fetch } from "node-fetch-native/proxy"` as the project's own `fetch` and withheld
  Net — but ONLY in the better-informed run: with the package absent the same call honestly read
  `Unknown`. A per-package effect count cannot see that; the comparison is what makes it visible.

  **Its header carries the one thing that must not be optimised away.** Most false positives carry
  `unknownWhy: no-node_modules:<pkg>` (globby resolving tsd's `expectType`, consola resolving
  `string-width` — both genuinely pure), so skipping that marker is the obvious noise reduction. The
  `fetch` cardinal sin carried THE SAME MARKER. Signal and noise are indistinguishable by that field:
  the instrument narrows thousands of functions to a handful, and a person traces each. Three of its
  first four hits were true negatives; the fourth was `require.resolve` reading the filesystem.

- **sqlite-jdbc is pinned into the standing corpus, and it is the only jar there that reaches the
  filter.** candor-java's report writer admitted a method for effects / entry-point / blindness / a
  declaring class, and NOT for being disclosed-incomplete — so a method whose only signal was
  uncertainty was omitted, and omission means PURE. Two callers in sqlite-jdbc read CERTAIN off callees
  disclosed `incomplete: [Db]`. Fixed in candor-java; gated here, where TWO oracles catch it
  independently: the honesty invariant, and oracle [2] (java 1708/1710 propagated against the published
  jar, 1713/1713 with the fix). Calibrated both ways before being trusted.

- **Rounds that found nothing, recorded because a negative result is only useful if it is written
  down.** Re-scan determinism: 28 reports byte-identical across all four engines. Purpose oracle over
  two fresh draws (reqwest, rusqlite, walkdir, sled, tempfile, notify, ureq, csv, tar-rs, swift-nio,
  swift-crypto, unstorage, okhttp, commons-io, hikaricp, httpclient, jsoup, commons-compress): every
  library reports the effect it exists to perform. §3.1 route equality byte-equal on ten third-party
  trees. `hyper` reporting zero `Net` is CORRECT — hyper 1.x contains no socket calls, the transport is
  the caller's, and the engine described the code rather than the package name.

## 2026-08-17 — staging ⟨0.29⟩ / 0.29.0, and the evidence path a test wrote over

- **`corpus.sh` gains oracle [4]: §3.1 ROUTE EQUALITY on code we did not write.** `ci/gate-equivalence.sh`
  asserts this already — over candor's OWN four crates, which is as far as its fixtures reach, and which
  is exactly where the ⟨0.29⟩ peek defect lived. Third-party trees have the shape candor's crates mostly
  lack: real exclusions, and MULTIPLE PACKAGES each writing their own report (rusqlite ships a `-sys`
  crate, walkdir a bin beside the lib). Cheap, because the projects are already cloned. CALIBRATED
  against the real defect by reverting the peek guard and re-running: all four projects diverge, and far
  louder than the in-repo fixture did — clap reports `count 3093` against its own report's `1519`, a 2×
  over-claim, where candor-query showed 276 against 129. Its vacuity guard keys on ATTEMPTS, not
  successes: keyed on successes it fired a fifth, FALSE "nothing was compared" finding beside four real
  ones, because every comparison failing looked identical to no comparison happening.

- **Post-release corpus rounds against the PUBLISHED artifacts, and one ⟨0.30⟩ candidate filed.** The
  engines were rebuilt from what a user actually gets — `cargo install` from crates.io, `npm install
  candor-ts@0.29.0`, the released jar, the released swift binary — and the standing corpus reproduced the
  local numbers exactly (java 1479/1479, rust 34/34, swift 55/55, ts 2/2). A fresh draw the corpus has
  never seen (reqwest, rusqlite, walkdir, execa, swift-nio, okhttp, commons-io) is clean on the purpose
  oracle: a library must not report zero of the effect it exists to perform. FILED from execa: `deny
  Exec` exits 0 while the ⟨0.29⟩ peek names 17 Exec functions it did not judge, 16 of them the library's
  own implementation — the axios residual, moved by ⟨0.29⟩ from silent to disclosed and still green.

- **`corpus.sh` oracle [3]: an exit code that could not fail, four lines below the fix for the report
  that could not fail.** The block refuses a MISSING REPORT — "an unrun check is not a green one" — and
  then treated ANY nonzero exit as `(discloses)`, so a missing BINARY passed the same check. FOUND by
  running the round against the PUBLISHED 0.29.0 artifacts: that tree had `candor-scan` and not
  `candor-query`, so the verb never executed and `rust exit=127 (discloses)` printed beside three engines
  that had actually answered — and the round said `corpus: OK`. The expectation is now stated positively
  (exit 1 = the gate fires); 0 is the cardinal sin, 127 is an engine that never ran, and anything else is
  reported rather than absorbed. Calibrated: the identical tree that printed OK now reports a finding.
  **The sibling route again — a rule applied where the work happened and not to the line beside it.**

- **`release.sh` step 6 WAITS for npm before it tells you to move the pins.** The pin-bump push is what
  starts the vscode + jetbrains jobs, and those `npm install` the exact `candorTsVersion` they pin —
  while step 2 only pushed the TAG, whose OIDC publish takes minutes. MEASURED TWICE: 0.16.0, and again
  on 0.29.0, where both IDE jobs died at 22:16:42Z on `npm error notarget No matching version found for
  candor-ts@0.29.0` and both went green on a re-run 19 minutes later with nothing changed. The remedy was
  already written down after 0.16 — *let the registries settle first* — but a note only a human can act
  on is a note that gets skipped at the end of a release, so the script waits (10 min, then DIES: the
  next thing it tells you to do is the push that starts those jobs). Skipped on a fixture tree.

- **⟨0.29⟩ / 0.29.0 PUBLISHED, and the cross-repo pins now name it.** `ENGINE_PIN`, `adopt/candor.yml`'s
  `CANDOR_JAVA_VERSION`, `adopt/candor-digest.yml`'s agents pin, and the vscode/jetbrains
  `candorTsVersion`/`candorJavaVersion` all move to 0.29.0 — after the releases existed, never before.
  The java jar URL was RESOLVED before anything pointed at it (HTTP 200, 1141969 bytes, byte-matching the
  release asset): a pin naming a URL is not the URL existing.

- **The VS Code extension version tracks its server pin again (0.16.0 → 0.29.0).** Gate 4 had been red
  since the pin passed 0.16.x; the workflow is path-filtered and last ran on 2026-07-16, so the drift
  surfaced in a single run months later. Bumping it earlier would have pinned a candor-ts not yet on npm
  — the propagation race this file already records — so it moves here, with the pins.

- **`release-stage.sh 0.29.0`** — build versions, rust inter-crate deps, `Cargo.lock`, the gradle
  version, `UMBRELLA_VERSION` → 0.29.0, and each engine's `## Unreleased` renamed to the cut. The spec
  DECLARATIONS moved separately, in their own commit, on their own axis; the cross-repo pins (`adopt/`,
  jbang, `ENGINE_PIN`, the vscode/jetbrains pins) stay at 0.28.2 until the release they name exists.

- **`release-preflight.sh` derives its conformance evidence path from `$ROOT`.** It read a fixed
  `/tmp/rel-conformance.txt`, which `release-test.sh` also writes — as a 36-byte stub, over the path the
  production run reads. A preflight could therefore report a conformance result it had not produced.
  The path is now keyed to the tree it judges, so a fixture run and a real one cannot collide.

## 2026-08-17 — the ⟨0.29⟩ pre-release panel: three oracle holes and a fourth engine nobody asked

- **`bin/corpus.sh` oracle [3] could not fail.** A scan that produced no report printed
  `(no report — skipped)` and returned, so an engine whose scan crashed — a rename, an empty tree, a
  hang — sailed straight through the one oracle built to catch its cardinal sin, and the run stayed
  green. A missing report is a finding now: **an unrun check is not a green one.** The `[ -x "$SW" ]`
  engine-absent skip stays, because "this machine has no swift toolchain" is a different sentence.

- **…and it asked three engines, never java.** The REFERENCE engine was absent from the cross-engine
  body-less-declaration oracle entirely — the sibling-route shape this family keeps finding, where a rule
  is applied where the work happened and not to the arm beside it. Its body-less declaration is an
  interface method, the same shape as the swift protocol already there. It now answers `exit=1
  (discloses)` on the real corpus rather than not being asked.

- **Oracle [2] dropped reports silently.** A report whose `.callgraph.json` sidecar was missing or
  unparseable was skipped with a bare `continue`, so an engine that lost every one of its reports printed
  as though it had been measured. Drops are counted and shown per engine, and an engine with reports and
  zero usable ones is a finding — **unmeasured must not read as passed.**

- **`AS-EFF-011` reaches SARIF.** `integrations/github/candor-sarif` learned the ⟨0.29⟩ `only` violation
  code, so a permission-form violation arrives in a PR as `PermissionScopeExceeded` rather than an
  unmapped rule id.

- **`release-preflight` gained `checkpin` rows for the IDE integrations** (`vscode ts`, `jetbrains ts`,
  `jetbrains jvm`), which had shipped a twelve-rung-old engine with nothing gating it.

- **Corpus round after the panel: 16 projects × 4 engines × 3 oracles, no findings.**

## 2026-08-15 — spec floor 0.28 published, then reviewed and patched to 0.28.1

- **Engine pins moved to 0.28.2** after the patch published. `PIN_ENFORCED_FROM` stays at 0.27.0.

- **0.28.2 — the patch's own patch.** A max-effort review of 0.28.1 found it had reopened the cardinal
  sin it closed, in two shapes: a `declare function` merged with a namespace read PURE (a
  `ts.ModuleDeclaration` has a `.body`), and a caller through a re-declaring intermediate abstract class
  vanished from the report entirely. Both live on npm and crates.io until 0.28.2. **The control guarding
  the second was vacuous** — it passed identically on an engine without the fix. The pattern this file
  recorded yesterday held for a third time: a fix aimed at a defect class is the likeliest place to
  reintroduce it, and its demonstration is where the self-deception lives.

- **`release-preflight` [10] WAITS for in-progress CI instead of failing.** `release.sh` steps 2–3 push
  the release tags, which start candor-ts's OIDC `publish` and candor-swift's `release` — so the very
  next invocation, the one that resumes at step 7, was GUARANTEED to see its own workflows running and
  fail. Waiting rather than ignoring: those runs are the npm publish and the swift release build, and
  cutting the umbrella before they finish points the front door at artifacts that may not exist —
  the same class the ENGINE_PIN guard prevents. Bounded at 20 minutes; `CI_NO_WAIT` for the everyday
  standalone check.

- **[11] reuses a green conformance result when nothing that could change it moved.** A release runs it
  at least twice and ran it SIX times on 0.28.1, at most two over changed inputs — ~330s each.
  The list enumerates what LICENSES a skip (changelogs, pins, docs), and that direction is the safety
  argument: listing what is RELEVANT means forgetting one path skips wrongly and silently, where
  forgetting an irrelevant one merely costs a run you did not need. Note this INVERTS the classifier's
  denylist-over-allowlist rule, because here skipping is the dangerous act. A dirty tree, a missing
  stamp, an uncomputable diff or any unlisted path all force the full run, and a FAILED run deletes the
  stamp so it can never be inherited.


- **Engine pins moved to 0.28.1** after the patch published — `ENGINE_PIN`, `CANDOR_JAVA_VERSION`,
  the candor-agents ref and the jbang `script-ref`. `PIN_ENFORCED_FROM` stays at 0.27.0: it names the
  FIRST release that enforces the §3.4 pin, which is history rather than a current-version field.

- **Floor 0.28 published** — crates ×4, npm with provenance, seven GitHub releases, the Homebrew tap,
  every pinned URL resolving (`release-verify: OK`). Ships the F1 body-less-declaration cardinal-sin
  fix and the ⟨0.28⟩ report-sink arming rung. `bin/candor`'s `ENGINE_PIN` moves with it;
  `PIN_ENFORCED_FROM` does NOT — that names the first release to enforce the §3.4 pin, which is history.

- **Then a review of that work found 19 findings, and 0.28.1 patches them.** The durable one is not any
  single defect: THREE of them were a defect of exactly the class the fix that introduced them was
  targeting — an over-charge guard that over-charged, a liveness check that could not fire in the
  failure mode it was written for, a self-gate built against file-level exclusion that exempted 1.8k
  lines. Each shipped with a passing demonstration that used the easiest shape rather than the weakest
  one. **A fix aimed at a defect class is the most likely place to reintroduce it.**

- **`release-stage.sh` now refreshes `Cargo.lock`.** It bumped the crate manifests and left the lock,
  which records the same member versions — so the first cargo invocation afterwards rewrote it, and if
  that landed after the staging commit (running the suites, or preflight's own conformance build),
  `release.sh` step 0 refused with "candor-rust has uncommitted changes" on a diff the operator had
  already reviewed. `--workspace` moves only the member versions, never dependency resolution, so it
  cannot smuggle a third-party upgrade into a release.

- **And `bin/release-test.sh` caught the fix to `release-stage.sh`.** Teaching the stager to bump
  candor-java's README `## Status` line broke the fixture run — the fixture had no such file, and `bump`
  treats an absent file as a MOVED SITE and refuses, deliberately, so the stage aborted and every later
  assertion failed with it. The fixture now carries the file and asserts the new site, which is the
  difference between a staged site being tested and merely being present. That harness exists because
  nine defects across 0.25 and 0.26 were found by publishing rather than by testing; this is the first
  time it caught one before a release rather than after.

- **`bin/release.sh`'s manual step 6 earned itself.** Step 7 refused to cut the umbrella while
  `ENGINE_PIN` still read 0.27.0 — proceeding would have shipped a 0.28.0 front door that fetches
  0.27.0 engines, with brew hashing that tarball. The script's own warning about the pin commit was
  exact too: `bin/candor`, `adopt/*.yml` and `jbang-catalog.json` count as SOURCE to changelog-lag, so
  a pins-only commit dies at the gate with the engines already published.

## 2026-08-14 — the environment reproduced, the corpus round made re-runnable, and every engine gating itself

- **Engine pins moved to 0.28.0** — `bin/candor`'s `ENGINE_PIN` (the line `candor update` fetches),
  `adopt/candor.yml`'s `CANDOR_JAVA_VERSION` and `adopt/candor-digest.yml`'s candor-agents ref. These
  name PUBLISHED artifacts, so they move after the release exists rather than with the version bump —
  0.24 shipped a jbang pin to a release that did not exist. `PIN_ENFORCED_FROM` deliberately stays at
  0.27.0: it names the FIRST engine release that enforces the §3.4 pin, which is history, not a
  current-version field.

Tooling and hygiene either side of the ⟨0.28⟩ floor publish.

- **`bin/corpus.sh`** — the 2026-08-13 corpus round, as something that re-runs. 15 tag-pinned real
  projects across four engines with oracles that need no ground truth. It exists because that round found
  two cardinal sins nothing else could: neither was reachable from a hand-written fixture, because neither
  was a case anyone had thought to write. Run it before a release.
- **`bin/probe.sh`** — an ad-hoc measurement gets the same treatment as a conformance row, after five
  measurement artifacts in one session versus zero falsified-row errors. Staleness keys on the newest
  SOURCE rather than the HEAD commit.
- **`bin/bootstrap-dev.sh`** — reproduce this environment on a fresh Mac. The script was wrong four times
  on first contact, each time because it checked the state the author HAD rather than the state a fresh
  box has; `dylint-link` is required by every cargo build in candor-rust and was missing from it.
- **…and the liveness guard added for that was ITSELF vacuous — the same defect, one layer up.** It
  asked whether the old version still appeared in candor-spec's CHANGELOG, which stays TRUE when the
  loop dies, so it never fired in the failure mode it was written for; it targeted a file the scan's own
  filter EXCLUDES, so it exercised a path the scan cannot take; and it goes FALSE when bumping a floor
  whose predecessor was never released, failing a clean tree. The scan is now one function and the probe
  calls THAT function on a fixture line that is definitionally a match — the real pipeline, on an input
  whose answer is known. Falsified: with the original `⟨$OLD⟩` bug reintroduced, the old guard stays
  silent and the new one fires. It also no longer reports through `bad`, which counted a broken scan as
  a missed declaration and told the reader the family was SPLIT.
- **`bin/spec-bump.sh`: the remaining-mentions scan reported success over a scan that never ran.**
  `⟨$OLD⟩` unbraced made bash read the multi-byte `⟩` as part of the variable name, so under `set -u`
  every iteration died and step 3 printed a green "no remaining mentions" — hiding the 40-line triage list
  the 0.28 bump needed. Braced, and the step now asserts its own liveness: a scan that finds nothing at
  all fails as broken rather than passing as clean. It also now warns that a floor bump rewords SPEC.md's
  Contents version line, so the MUST ledger will report it unclassified until re-anchored.
- **Every engine's AGENTS.md now points at the umbrella** (all five, with each repo's embedded-copy drift
  gate re-synced in the same commit). An agent landing in one engine repo learned that engine and stopped;
  a polyglot repo scanned with one engine gets a confident answer about one language and nothing that
  says so.
- **The self-gate exclusion vein, swept four-way.** candor-ts had no self-gate at all; candor-swift and
  candor-java had one that carved out the subprocess surface a whole FILE or PACKAGE at a time, leaving
  regions where a new `Process()`/`exec` was caught by nothing. All three now declare the exempt UNITS and
  scan everything else — measured strictly stronger: an unexplained `Process()` added to candor-swift's
  `main.swift` reddens the new gate and passes both halves of the old one. candor-rust needed no change.
  The policy STRING got weaker (`deny Net Db`) while the gate got stronger, which is the point: a policy
  is only as strong as the scope it is actually evaluated over.
- **`bin/corpus.sh` and `bin/probe.sh` were failing the umbrella's own shell-lint**, and had been since
  they landed — nothing surfaced it until release-preflight's CI check ran with an authenticated `gh`.
  Two `ls | grep` pipelines (which turn a non-matching glob into a silent error) replaced with a glob
  loop, and two declared-but-unused locals removed, one of them a positional placeholder callers were
  passing purely to be shifted away.
- **`bin/probe-causes.sh` placeholder verdicts drop their `spec` key** — like the wrapper's, they assert
  REPLACEMENT, so the version was a literal needing a bump every floor.
- **The test-fixture leak is closed** — `$TMPDIR` held 50,494 `candor-*` directories, 96% of them from one
  candor-ts helper that minted a tree per fixture and removed none. Swept, and both candor-ts and
  candor-swift now clean up after themselves (keeping trees when a run FAILED, since that is when their
  paths are printed and wanted). A full suite run now adds zero.

## 2026-08-10 (later) — the release panel, and what it found in the same day's work

A go/no-go panel over the unpublished ⟨0.28⟩ work. Verdict was NO-GO, and the pattern in the findings was
one habit rather than eight mistakes: **the rule was applied where the work was, and never to its sibling
route.** Six behavioural defects, three of them introduced that morning by the very commits that closed
the original ones.

- **⟨0.28⟩ was half-shipped** — the scan CLI in five engines, the `gate --report` verb in none. A gate that
  FIRED left the operator's first named sink publishing a previous run's green. Two lenses found it
  independently, and conformance row (b19) — written that morning — exists because "a route is not covered
  by its sibling".
- **`candor-agents observe` had no sink layer at all**, and three regressions: a duplicate sink naming
  `.candor/config` destroyed it, `candor-query gate` overwrote a `CANDOR_CONFIG` file, and agents put two
  JSON documents on a stream that had carried one.
- **The §3.3.1 input exemption covered the run rather than the path**, so refusing one sink left the others
  publishing whatever they held.
- **`part.sh --check` printed an all-clear having checked nothing** when invoked as `bash part.sh --check`
  — `$0` was a bare name, the id list came back empty, and it reported success at exit 0. In the file
  whose whole purpose is preventing exactly that.
- **PART 36 dropped candor-ts and candor-swift silently** when either was absent, while the agents arm
  printed a note — so every row written that day inherited a green covering fewer engines than it claimed.
- **Two published claims rested on contaminated measurements.** "One engine refused" (in the SPEC's own
  rationale) came from handing that engine a second POSITIONAL and recording its extra-argument refusal as
  a duplicate-sink one; a cited byte count belonged to a different cause. Both corrected against re-runs,
  not deleted.

Everything above is fixed, pinned, and each new row demonstrated failing against the engine with its rule
disabled. The probe's own pair count was 4x (incremented inside the engine loop) and is now counted once.

## 2026-08-10 — the exit-2 cause matrix grows a generator, and it finds a cardinal sin

- **`bin/probe-causes.sh` now GENERATES the argv instead of only listing causes** (`CANDOR_SWEEP=1`): every
  ordered pair from a small token alphabet, against each engine, on both sink forms, on BOTH the scan and
  `gate` verb routes — 888 cells, and it found a cause the twelve-entry hand list did not hold. An extra
  positional was a GREEN GATE in candor-scan (the last positional silently won, so it scanned the other
  tree) and an empty stream in candor-swift. Both fixed; conformance PART 36 (b18).

  Two construction errors are recorded in the file because the first run's findings were all artifacts:
  `--gate-json` was in the alphabet while the cells append their own sink (you cannot arm a sink whose
  specification is the broken part), and the sink was appended AFTER the argv under test, so a
  value-taking flag swallowed it. The real defect only appeared once both were removed.

  And the number that makes "ok across every pair" mean something: cells that actually REACH exit 2 are
  counted separately (799 of 888), and a sweep where that count is zero fails as VACUOUS.
- **The `gate` VERB route gets cells at all.** It had been named as NOT COVERED for a release; naming a gap
  is not measuring it, and it held a defect — an unreadable config left the stream empty in candor-scan and
  candor-ts while java and swift wrote the refusal. The route needs its own EFFECTFUL fixtures (a gate over
  a clean report exits 0, so every cell would be "not exit 2 here" — a probe that never asks its question)
  and a CONTROL asserting the gate fires, which is what caught java sitting unmeasured because it writes a
  report only with `--json <file>`.
- **The engine-pin cell is INVERTED, and that is the point.** Asserting exit 2 for a pin on the gate route
  made all three measured engines look defective; SPEC §3.4 "Scope" had already excluded `gate --report` by
  name. The cell now asserts what the spec requires — the pin must NOT change an evaluator's answer.
- **`just props`, `just conformance-part`, `just conformance-parts-check`** wired in, and `just check` now
  runs the policy-parser properties. The `conformance-part` recipe had been written against an env var
  `run.sh` never read — it would have run the whole 476s suite and looked like it had filtered.

## 2026-08-07 — the 0.27 rungs land four-way, and two 0.28 rungs are recorded (released 2026-08-09 as 0.27.0)

- **Tooling the 0.27 release proved was missing.** `bin/probe-causes.sh` runs the exit-2 cause matrix —
  every cause a user can TRIGGER (12), against every engine, on BOTH sink forms (68 cells) — because
  counting exit SITES is the wrong measure (25 in one engine, 30 in another) and because the two sink
  forms are different properties: one engine streamed a refusal correctly while leaving a previous run's
  `{"ok": true}` on disk. A `justfile` fronts build/test/conformance/probe/lint, starting with the rust
  build, which is `-p candor-scan -p candor-query` and NOT a root `cargo build` — that mistake aged a
  release binary eight days and produced a review finding for a defect that did not exist. And
  `shell-lint.yml` runs ShellCheck over `bin/`, which found three `cd` calls in the PUBLISHING script
  with no `|| exit` — a failed `cd` there runs `cargo publish` from the wrong repository.

- **ENGINE_PIN and the `adopt/` pins move to 0.27.0.** They name published artifacts, so they move
  AFTER the release exists — `release.sh` step 7 refuses until they do, because the umbrella tarball
  carries the pin and Homebrew hashes it: cutting the front door early ships a 0.27.0 installer that
  fetches 0.26.0 engines.

- **`release.sh`'s step-7 remedy no longer garbles itself, and the harness now renders it.** The text
  telling an operator that a pins-only commit dies at changelog-lag put filenames in backticks inside a
  double-quoted string — live command substitution, so it printed "CHANGELOG. ,  and
  jbang-catalog.json all count as SOURCE", losing exactly the three names it exists to give. `bash -n`
  cannot see this: it is valid syntax. This die fires on every release's FIRST pass by design, so it is
  the one message an operator is guaranteed to read. `release-test.sh` now RENDERS the block and asserts
  all three names survive — 59 assertions, and the assertion was checked against an unescaped copy to
  confirm it discriminates.

- **The release machinery could not clear the state it produces, and then broke on its own fix.**
  `_stage_changelogs.py` SKIPPED any repo already carrying a `## [0.27.0]` heading — which is every
  engine, since writing the heading early and letting new work land under a fresh `## Unreleased` above
  it is how this project works. Preflight [9] stayed red on the stranded sections and `release.sh` gates
  on preflight, so the only route left was hand-editing six changelogs, which is what lost three steps on
  0.24. It now FOLDS, and candor-spec is in the loop at last (it was checked by preflight and skipped by
  staging — the repo the rung is AUTHORED in was the one repo staging could not stage).
  - **…and the wrapper died on the new verb.** `release-stage.sh`'s `case` knew `OK`/`SAME` only, so the
    first `FOLD` line hit its `die` arm and the canonical staging run exited RED over edits already
    correctly on disk. The 55-assertion harness could not see it because the fold rows drove the helper
    directly and never the wrapper — a test that bypasses the integration point tests the wrong thing.
    There is now a row that drives the wrapper, on its own copy of the fixture.
  - **The release notes would have read `## Unreleased`.** After a fold, candor-spec's top section is the
    fresh empty heading, and the notes extractor's position fallback picked it up — passing the empty-file
    and whitespace-only guards with one line of camouflage. It now tries the floor-shaped heading first
    and skips an empty Unreleased in the fallback.
  - **The umbrella's SECOND `(unreleased)` heading stayed unreleased.** THREE are live at HEAD (this entry was written when it was two, which is
    itself the reason the count belongs in the code and not in prose — the marking handles all of them);
    one was marked per
    run, so the older section shipped mislabelled inside the tag and a re-run mutated the file although
    the contract says re-running is a no-op. All of them are marked now.
- **…and the harness row added to catch that was green locally for a reason CI does not have.** Every
  commit in `release-test.sh` passes `-c user.email=… -c user.name=…` because a CI runner has NO git
  identity and a bare `git commit` fails there; the two new ones omitted it under a `2>/dev/null`. On the
  runner they failed silently, the copied fixture stayed dirty, `release-stage.sh` correctly refused it,
  and the row blamed the wrapper for its own setup. Green locally / red in CI, reintroduced inside the
  test written to catch an integration gap. The setup is now checked rather than assumed, and the fix was
  verified by reproducing the runner (`HOME=/tmp/nohome GIT_CONFIG_GLOBAL=/dev/null`).
- **A heading claimed a release that does not exist.** `## 2026-08-05 … (released 2026-08-05 as 0.27.0)`
  was written by an aborted staging run on the 5th; no 0.27.0 artifact exists anywhere (npm, crates.io
  and every GitHub release still top out at 0.26.0 — resolved, not assumed). It would have shipped inside
  the v0.27.0 tag with a wrong date, and the `re.sub` that marks headings matches `(unreleased)` only, so
  re-staging could never have corrected it. Back to `(unreleased)`, which is both true and re-stageable.
  The root cause is that staging writes "released" at STAGING time, before anything is published —
  recorded rather than fixed, because moving it would mean a second pass after the publish.
- **The empty-Unreleased skip in the notes extractor knew one spelling.** `## [Unreleased]` — the
  bracketed form this family also writes — slipped past it and published as a one-line release body.
  Unreachable for 0.27.0 (only the umbrella reaches that fallback and it has no Unreleased heading), but
  a one-spelling guard is exactly how the defect it fixes got in.
- **The umbrella release was cut before `ENGINE_PIN` moved.** Steps 3–4 released and tagged the umbrella
  while the pin still named the previous line, and `update-candor.sh` hashes that tag's tarball — so brew
  would ship a 0.27.0 front door whose `candor update` fetches 0.26 engines, invisible until a new
  install runs `candor doctor` and reports spec drift against itself. The v0.26.0 tag sits on the pin-bump
  commit, which says the operator hit this and worked around it by hand. The umbrella now goes LAST,
  behind a guard that refuses unless the pin already names the version being cut — a check, not a comment.

`bin/release-test.sh`: 49 → 57 assertions. Every new group was run against a reverted copy first and
fails there. All of the above was found by a go/no-go review panel, not by the machinery's own tests.

- **Four stray scan artifacts removed from the repo root.** `report.agents.Fleet.*` and
  `report.t-agents.Fleet.*` are output from scans whose working directory happened to be this repo; two
  went in via `git add -A` and two more were already tracked from an earlier review commit. Nothing
  references any of them, and they would have ridden the v0.27.0 tarball the brew formula hashes.

- **`.candor/run` was a SIXTH pin parser, and it had the old grammar** — while its own header says
  "READING THE CONFIG MUST AGREE WITH THE ENGINE THAT READS THE SAME FILE". A junked line qualified for
  another implementation refused the run (reintroducing at the front door the family-wide outage the
  engines had just closed), and conflicting duplicate lines were silently last-wins where every engine
  treats them as malformed. Both aligned. While fixing it, an apostrophe in one of the new awk COMMENTS
  terminated the single-quoted shell string and broke the script at parse time — caught by running it,
  and the edit now asserts the block stays quote-clean.
- **`candor init` in a POLYGLOT repo wrote an unqualified pin** while the comment beside it promised "one
  qualified line per engine, written below" — code that did not exist. It now writes one qualified line
  per detected engine, each naming the version of the engine that actually scanned.
- **`docs/privacy-manifest-quickstart.md`** — turnkey instructions for the Swift privacy manifest,
  written and then FOLLOWED against three shipping open-source apps.

- **`release-verify.sh` verified the release and not the front door.** It derived the `candor update`
  URLs from the version under test, which asks "does v0.27.0 have assets?" — not the question a
  consumer's machine asks, since `candor update` and `candor init` fetch whatever `ENGINE_PIN` says. A
  release that forgot to move the pin therefore published a working version while every install kept
  pulling the old engine, and the verifier passed it. That is the literal 0.18-engines-under-a-0.23-
  umbrella failure. It now READS `ENGINE_PIN` and both `adopt/` pins and fails on a mismatch — proven by
  running it against the current pre-publish tree, where all three are correctly red.
- **Preflight [7] compared a version string and never asked whether the jar exists.** `release.sh` needs
  the file at step 3 — *after* crates.io (unyankable) and the npm tag — so a never-built jar kills a
  publish part-way with artifacts already out. It now asserts the file, proven by moving the jar aside
  and watching the check go red.

- **A four-lens adversarial panel reviewed the whole wave; three of four said DO-NOT-SHIP, and were
  right.** The regression lens said SHIP and is the evidence that matters: before/after binaries built
  in throwaway worktrees, compared on REAL repositories, gave byte-identical reports, verdicts, exit
  codes and stderr across five engines for anyone who has not adopted the new key.
- **Five of the twelve `adopt/candor-run` assertions could not fail** — the conformance PART 13b defect
  class, in glue that ships into consumer repos, written hours after that lesson. The baseline row ran
  `sed` over a config the test itself had written and never invoked the runner; two pin rows asserted
  only a nonzero exit, which cannot tell "read the pin" from "failed to read it"; and two rows used an
  unobtainable pin, so engine resolution exited before the code under test ran. Rewritten around a stub
  engine so all sixteen rows are reachable, and verified by mutation.
- **The Swift adoption path was dead on arrival.** candor-swift's latest release carries no assets, so
  `.candor/run` 404'd with no version that would fix it while `init` called it "the gate as one
  command". The runner now falls back to an installed candor-swift — safe only because the engine
  enforces the pin itself, which is the guarantee the Rust arm lacked before today.
- **`candor init` pinned the wrong engine.** It wrote the umbrella's `ENGINE_PIN` while the baseline
  beside it came from whatever engine was installed — different whenever a developer is ahead of the
  umbrella, which is the normal state between releases. Since engines now enforce the pin, init was
  generating a repo whose first `.candor/run` refuses. It now pins the engine that actually scanned.
- Smaller, all from the same pass: `blast` survived in two README prose lines after only the code fence
  was fixed; the subdir sweep compared a logical `pwd` against a physical one, so under `/tmp` every
  project reported ITSELF as an ungated sibling; a missing `.candor/config` died inside `awk` under
  `set -e` before its own remedy could print; the Bitbucket step had no `cd` for a monorepo; the GitHub
  workflow cached cargo but not the directory the engine installs into.

- **`adopt/candor.yml` now says which pin is which.** It keeps `CANDOR_JAVA_VERSION` (it chooses the jar
  to download) but records that `.candor/config`'s `engine` key is the one every engine ENFORCES, and
  that the YAML variable is checked by nothing. A family shipping two competing pin mechanisms without
  saying so is how the decoupling the §3.4 rung exists to end comes straight back; filed in the backlog
  to consolidate onto `.candor/run`, since an annotation is not a fix.
- **Four stale backlog entries corrected**, each of which would have sent an implementer the wrong way:
  the zero-match P1 is SHIPPED (and java did not differ, which the entry assumed untested); the
  read/write-direction rung must follow ⟨0.27⟩ `fs` — kinds TRAVEL and an undetermined contributor
  SUPPRESSES the field — not the direct-only shape it originally prescribed; the optional-vocabulary
  design question now has its stated prerequisite in `resolves`; and the `execute`-kind entry claimed an
  in-family precedent in rust that was half false (the field was hardcoded empty, never populated).

- **BACKLOG P1: the stale-document rule binds the REPORT, not just the verdict.** A scan that exits 2
  leaves the previous `report.json` byte-identical, and a downstream `gate --report` then goes green over
  a report the failed run never produced. SPEC §3.3.1 ⟨0.24⟩ already says this and no engine implements
  it — the ⟨0.27⟩ arming work closed the hole for the verdict and left the report channel open, one step
  upstream of the gate it had just made fail-closed.
- **BACKLOG P1: a zero-rule policy reads as a clean gate in the machine channel.** `--policy <a README>`
  writes `{"ok": true, "violations": []}` and exits 0 in all four engines — byte-identical to a gate that
  ran and found nothing. The human channel warns per line; the artifact a CI wrapper reads says nothing.
  PART 32's "a rule that binds nothing is disclosed" ruling, one level up.

- **BACKLOG: `PHPickerViewController` probably needs no photo-library key, and candor says it does** —
  a probable false "missing key" on a real project, recorded rather than fixed because Apple's key page
  names no symbols at all, so the evidence that settled the `CMMotionManager` over-report does not
  transfer.
- **BACKLOG: the ⟨0.24⟩ byte-equality MUST fails on a multi-crate workspace.** 41 of 43 real projects
  produce a `gate --report` verdict byte-equal to the scan's; the two that do not are both cargo
  workspaces where two crates share a function name, and the verdict's `fn` carries no crate qualifier,
  so the report route collapses two violating sites into one. Every conformance gate fixture is a single
  package, so the collision cannot arise there.
- **BACKLOG: a configured dep that cannot be read gets two different answers.** java and swift exit 2;
  rust and ts continue at exit 0 — rust qualifying the omission with a coverage disclosure, ts with only
  a "skipped" note. Both postures are coherent; one config with two meanings is not. Found by the new
  generative config differential on its first clean run, in a cell no hand-written conformance row
  covers.

Both format rungs are recorded rather than built: each needs a wire-format field, so each wants a version and a
conformance part rather than four independent additions — and ⟨0.26⟩ already measured that a PARTIAL
artifact can answer worse than an absent one.

- **docs: the privacy-manifest quickstart now says how to pick the right `Info.plist`.** Following the
  page's own instructions on a multi-target repo picked a ShareExtension's plist and printed four
  "missing key" findings that were pure artefact — a reader could reach that state and conclude the tool
  is wrong.

## 2026-08-05 — the umbrella becomes usable from nothing (released 2026-08-09 as 0.27.0)

- **`candor init` now emits the consumer glue, not just the policy** — the three things every adopter
  was hand-rolling per repo. Driven by a real adoption (the field case), whose hand-written versions of all
  three are what these were written against.
  - **`.candor/run` — the gate as one command, committed with the code**, and the generated CI step
    now CALLS it instead of restating the gate. CI ran one command and a developer ran another, so
    "it passes locally" and "it passes in CI" were two different claims. It also means the engine
    version appears in exactly one place: `.candor/config`'s new `engine` pin (spec §3.4), which the
    runner reads to decide what to fetch. It used to be restated in CI YAML, decoupled from the
    baseline it is married to, with nothing making the two move together.
  - **`.candor/bitbucket-step.yml`** — a paste-ready Pipelines step, deliberately NOT wired in.
    `bitbucket-pipelines.yml` holds every pipeline a repo has, and generating over it would destroy the
    build; the repo that already has one is exactly the repo that cannot afford that. (GitHub Actions
    gets a whole file because its workflows are one-per-file.)
  - **`.candor/README.md`** — what is committed and why, plus an *"use it to investigate, not just to
    gate"* section: `show`/`where`/`callers`/`impact`/`diff` with the moments to reach for them (before
    editing a function, after a refactor, when auditing an effect). It LINKS the concepts rather than
    restating them — a copy in every consumer repo is a copy that goes stale silently. Written to
    `.candor/`, never over the repo's own AGENTS.md or README.md: those belong to the consumer.
- **`candor init` writes the `engine` pin** into `.candor/config`, so the version a repo intends is
  declared in one place. Every engine refuses a mismatched pin (exit 2), pinned by conformance PART 33. Engines already refused a
  baseline whose §2.1 build id differed from the running one — but a build hash is not something a
  consumer can *declare*, and that refusal lives inside the baseline comparison, so a policy-only gate
  had no coupling check at all. A declared pin also tells `.candor/run` and the CI step which engine to
  fetch, which is what collapses the version to one place.
- **Fixed: `init` misread a standalone repo as a monorepo subdirectory under any symlinked path.**
  `git rev-parse --show-toplevel` always answers with the PHYSICAL path while a bare `pwd` answers with
  the logical one, so on macOS (`/tmp` → `/private/tmp`) they never matched. The prefix strip then failed
  too, producing a workflow named `candor--tmp-initdemo.yml` carrying `working-directory: /tmp/initdemo`
  — an absolute path that cannot resolve on a CI runner. Found by running `candor init` in `/tmp`.

- **Adversarial review of the above found six defects in the generated runner, four of them able to
  change or suppress a CI verdict.** Recorded because the shapes recur:
  - **A failing `curl` killed the gate.** `set -euo pipefail` plus `latest=$(curl … | sed …)` meant that
    offline, a DNS timeout, or a rate-limited 403 failed the assignment and `set -e` ended the script
    **before the engine ran** — exit **6**, silently, from the one function whose comment promised it
    could not affect the verdict. Every substitution there now ends in `|| true`.
  - **A failed build exited 1, the POLICY-VIOLATION code**, while the gate had never run. It is 2.
  - **The pin reader disagreed with the engine reading the same file.** `$NF` of the first `engine` line
    took the last token of an inline comment (`engine v0.26.0 # was v0.25.0` fetched **0.25.0**), ignored
    the `<impl>` qualifier, and took the FIRST line where candor-java takes the last. Each silently runs
    the wrong engine. It now strips comments, resolves the qualifier, and refuses what it cannot read.
  - **The Rust arm never enforced the pin at all** — `command -v candor-scan` short-circuited, so any
    version on PATH ran and `$VER` was never consulted. It now checks the version and installs the pinned
    engine into a versioned root rather than over the developer's own binary.
  - **`--regen` could again write a file nothing reads**: the prefix was guessed as `<dir>/baseline`,
    so any renamed baseline got a *different* file written, left the real one stale, and exited 0 while
    printing "unchanged" and "regenerated" together. It now scans to a temp prefix and copies to exactly
    the path the config names, and an unchanged baseline is exit 2 rather than a note.
  - **Engine resolution ran before argument validation**, so refusing a mistyped verb first downloaded an
    engine — and if the pinned one could not be fetched, the refusal never printed.
- **`changelog-lag` greened over an ordinary merge.** Recency was judged by committer DATE, and a feature
  branch's commits land on main *after* the changelog moved while carrying *older* dates — so merged work
  described nowhere read as covered. It now asks the question dates cannot: is there a source commit that
  is not an ancestor of the changelog's last touch? Also: its repo list is an allowlist in a script whose
  header argues against allowlists, so preflight [8] now fails if it drifts from the list the release cuts.
- **`bin/changelog-lag.sh`, wired into preflight as check [5b]: no CHANGELOG may lag its own source.**
  [5] asks whether the file describing this release *mentions* this release — a necessary condition that
  a section cut at staging time passes forever after. `release-stage.sh` renames `## Unreleased` to
  `## [X.Y.Z] — <date>` when the release is cut, work then continues and lands inside it, and the
  narrative stays describing the tree as it stood that morning. The 0.27 sections said "resolves + fs
  kinds" while the release had grown thirty privacy keys, `--target`, `--xml`, a new §2 field and three
  rounds of review fixes; [5] was green throughout. [5b] asks the missing question — did the description
  stop moving while the thing it describes kept going? — and names the commits, so triage is a read.
  It found 33 undocumented commits across seven repos on its first run, which are now written up.
  **Two of its own designs were wrong and both are recorded in the script.** Requiring every source
  commit to touch CHANGELOG.md flagged work that *had* been documented one commit later, and a rule that
  cries wolf is a rule nobody reads. Then listing the directories that hold source went green on seven
  repos while silently skipping two of them — candor-ts ships `.mjs` at the repository root, candor-agents
  ships a python package, and neither name was on the list, so both printed nothing rather than a pass or
  a fail. That is this project's own cardinal sin wearing a shell script, so the set is now a denylist:
  it names what does not ship, and a repo that cannot be measured FAILS rather than vanishing.
- **`gate`, `gains` and `diff` are EXCLUDED from the auto-scan below**, and the exclusion is the point
  rather than an exception to it. `gate --help` says it applies a policy to an *existing* report, and its
  exit 2 means unevaluable — so auto-scanning turned a CI job whose scan step was deleted or misordered
  from a loud exit 2 into a green exit 0. That inverts the fail-closed guarantee the gate exists for, and
  it composed with the zero-match silent green, now closed four-way by the ⟨0.27⟩ §4 rule.
- **A capability refusal now precedes any write.** `candor privacy-manifest` in a Rust project refused —
  after auto-scanning and writing `.candor/`. A usage error must not mutate the working tree.
- **The auto-scan triggers on "no REPORT", not "no `.candor/`".** `candor init` commits `.candor/` and
  gitignores the report, so the one repo shape `init` produces was the shape that got the old lecture
  instead of the scan.
- **`adopt/candor-init` is found in the brew layout too.** It was resolved only as `$tooldir/adopt/…`,
  which exists in a git checkout and not in a brew install, so a brew user got a baseline-only `init` and
  a "policy proposal skipped" line while the formula's caveats promised the full gate. It degraded rather
  than failing, which is why it went unnoticed; `adopt_tool` now runs the same two-layout search the hook
  scripts have always used. Verified in both a real checkout and a simulated brew prefix.
- **Two more copies of the sidecar rule** — the python and grep forms in the status dashboard — learned
  `.locs.`, which makes six and seven copies of a rule the centralising commit claimed to have reduced
  to one.
- **`--target` added to both value-flag skip lists**, so `candor scan --target X .` finds its positional;
  `init` now checks the pinned Swift release actually carries a binary before calling the generated
  workflow ready (it would have 404'd on first run); and `CANDOR_NO_AUTOSCAN`/`CANDOR_NO_AUTOFETCH` are
  documented in `--help` rather than only in source comments.
- **Two commands from nothing: `brew install candor` → an answer.** A verb that needs a report and finds
  none now SCANS first (saying so, and saying it wrote `.candor/`) instead of printing the one command
  the user could have run; an engine that is not installed is fetched at the pinned version from the same
  registries `candor update` uses, announced before the network is touched. `CANDOR_NO_AUTOSCAN=1` and
  `CANDOR_NO_AUTOFETCH=1` restore the refusals for CI that should fail rather than act. Telling someone
  to go and run the only possible next command is a dead end with extra steps.
- **`candor init` generates a Swift CI workflow.** It used to print "the Swift engine needs macOS + a
  source build … so no drop-in workflow is generated" — a dead end inside a generator whose entire job
  is producing a workflow that runs. Now emits a `macos-14` job that curls the released binary, with
  commented lines for `--target` and a per-plist `privacy-manifest --verify`.
- **Swift engine resolution** now checks `~/.candor/bin` as well as PATH, across all six lookup sites
  (scan, query, the availability probe, and three status surfaces) — otherwise a binary `candor update`
  fetched would be invisible to the tool that fetched it.

## 2026-08-05 — spec 0.27: a producer declares which refinements it computes (released 2026-08-09 as 0.27.0)

⟨spec 0.27⟩ the rung: `resolves`, a top-level envelope array naming the optional §2 refinement surfaces
a producer actually computes — so an absent optional field means "undetermined" only when the surface is
declared, and "not computed here" otherwise. Plus §2 `fs` kinds travelling the call graph four-way, with
an undetermined contributor suppressing the field rather than emitting a partial one.

Umbrella-side in this cut:

- **`--help` for a verb the local engine lacks is no longer a dead end.** `candor show --help` in a Swift
  project printed a full page describing a verb candor-swift does not implement. Help now carries the
  same note the refusal does, and stays SILENT when the arm cannot be determined — an empty tree, a mixed
  manifest, or a `.candor` holding two engines' reports, which is the ordinary shape once dep reports are
  chained. `gate` and `privacy-manifest` gained real help text; routing them had only moved the dead end.
- **`spec-bump.sh`** — rehearse a floor bump instead of discovering it in CI. Its `bad()` printed without
  counting, which produced three false greens (a moved declaration site reported "the family is GREEN"
  with one engine still on the old contract); its two siblings in `bin/` both count, and now so does it.
- **`scripts/android-permission-coverage.py`** — measures whether an Android analogue of the privacy
  manifest can read a vendor-published API→permission mapping. It can, for the system surface; the
  ContentResolver surface has zero annotations, so the consumer-privacy half is a value-provenance
  problem. See BACKLOG.md.

## 2026-08-02 — spec 0.26: a sidecar's KEY SET is its manifest (released 2026-08-04 as 0.26.0)

⟨spec 0.26⟩ **§2.2 — an absent type in the hierarchy sidecar is UNANSWERABLE, never "has no supertypes".**
A producer emits a key for every type it indexed (`[]` included); a consumer treats a type absent from a
present sidecar as unanswerable and DISCLOSES rather than dropping. Adds the optional `@unanalyzed`
diagnostic key.

The measurement that made it a format change rather than a consumer patch: with only the sidecar doctored
on a real scan, removing ONE entry dropped a reacher from `callers --include-unknown`, while removing the
sidecar ENTIRELY left the answer correct. **A partial sidecar was worse than an absent one** — and no
consumer can patch around that alone, because without a manifest it cannot tell a producer's silence from
its answer. java and ts behaved identically, which is evidence about the FORMAT rather than either engine.

Engine work in all four: java `78aad6d`, ts `caeda66`, swift `ea3de21`, rust `4cae735`. Pinned by
conformance **PART 30 (P6)** — the property the self-differential family was missing, since P2 and P3
degrade the chained dep REPORT and nothing degraded a SIDECAR.

Engine pin unchanged at 0.25.0: the rung is built and conformance-pinned but not yet published.

## 2026-08-02 — spec 0.25: an ambiguous join key is UNIONED, not dropped (engine pin 0.25.0)

⟨0.25⟩ SPEC §2 chaining rule 1 REVERSED: through 0.24 it prescribed dropping an ambiguous key, which took
the calling function out of `functions` — a ⟨0.21⟩ purity claim over a call the engine had just declared
itself unable to name. All four engines already UNION, and conformance pins it, so an engine conforming to
the 0.24 text would have failed the suite. **No engine work: this is the contract catching up.**
`ENGINE_PIN` moves to 0.25.0 with the floor.

## 2026-08-01 — spec 0.24: contributes, ambiguity, and a gate that can now go red (engine pin 0.24.0)

The family floor moves to **spec 0.24** — all engines at **0.24.0**, `ENGINE_PIN` bumped, so `candor update`
fetches the 0.24 engine line. This changelog had lagged at 0.18 while the pin moved several times beneath
it; the intervening rungs are recorded in
[candor-spec's changelog](https://github.com/tombaldwin/candor-spec/blob/main/CHANGELOG.md), which is the
authoritative contract history.

**CONTRIBUTES**, **`ambiguous:` as a fifth reason kind**, the frontier's **unanswerable-condition rule**,
**`gate --report`**, **locale-independent ordering**, and **`--class` semantics**, pinned four-way by
conformance PARTs 24–27.

**If you run candor in CI, read this one.** This is the first rung that can turn a **green gate red**: a
`--strict` step on `unverified` or `fix-gate` that read green over a report `gate --report` refuses now exits
2. That green was the defect — the advisory verb was reporting a cleaner answer than the gate would have
given over the same evidence, and §3.2 now states the law as a containment: an advisory verb may be **less**
certain than the gate, never **more**. Measured at 0 flips against trusted dependency reports and 36%
against stale ones, so a newly-red step is telling you the reports it read were stale.

**Fixed here, and it affected adopters directly:** `adopt/candor-digest.yml` pinned `candor-agents@v0.23.0`
after a repair of mine that was itself the regression — the pin it "fixed" was correct, and the change
quietly moved every new adopter one release back. It now tracks the release line at `v0.24.0`.

## 2026-07-16 — spec 0.18: the trust-trio (engine pin 0.18.0, umbrella 0.18.0)

The family floor moves to **spec 0.18** — all engines at **0.18.0**, `ENGINE_PIN`/`UMBRELLA_VERSION` bumped.
A pinned-tool-surface rung (no report/verdict change) closing three ways the tool could quietly mislead, each
pinned four-way: the **`--strict` advisory-verb CI gate** (`fix-gate`/`gains`/`unverified` advisory at exit 0,
`--strict` → exit 1 while a finding remains; a typo'd flag rejected loud, never a swallowed disarmed gate),
and the **surface/`tour` mostly-Unknown disclosure** (never "nothing hidden" over a ≥⅓-Unknown graph; a
`tour --json` `unknown: {count, total}` field). Hardened by a Fable-model code review that caught two latent
cardinal-sin edges (swift's un-gated scan opener; java's single-dash flag swallow).

## 2026-07-10 — the owner digest (visibility for the silent gate)

The gate is deliberately silent when nothing is wrong — so nobody sees it working. The **digest** closes
that gap without adding developer-channel noise: an owner-facing protection report over the activity the
gate already logs.

- `integrations/DIGEST-SPEC.md` + the `candor-agents digest` renderer (P1); the gate now logs **outside**
  the agent hook so "held the line in CI" is real (P2, `integrations/claude-code/`); and the whole gate
  feeds it — the pure-jar PR path logs via `candor-agents log-gate`, wired opt-in in `adopt/candor.yml`,
  plus a scheduled `adopt/candor-digest.yml` that renders the report to the run summary, commits it, and
  optionally pushes to Slack (P3). Dogfooded over candor-java's own bytecode; two report-wording fixes fell
  out (shipped as candor-agents 0.8.3).

## 2026-07-10 — the gains supply-chain wedge (prototype)

`candor-gains` (local prototype): a version-pair driver over the `gains` query that flags what a dependency
*upgrade* newly lets it do — the corpus doubles as the cache (a callgraph existence oracle), signal-tiered
(existing-code-gained / new-function / Unknown / cross-cutting). A demand-probe landing page is live at
`candor.poly.io/gains/`.

## 2026-07-10 — the whatif code action reaches both IDE clients

The **VS Code / Cursor / Windsurf** thin LSP client extension shipped; with the JetBrains client (via
LSP4IJ) both IDEs surface the `candor: what if <fn> performed <Effect>?` code action from `candor-lsp`
(candor-ts 0.8.9) — the edit-time blast-radius surface, no client-side analysis code.

## 2026-07-08 … 07-03 — the JetBrains plugin

`candor-intellij` — an LSP4IJ client bundling a pinned, self-refreshing candor-java server, verifier-clean
across 6 IDE targets, its build gating its own embedded server (a verify-server handshake). Uploaded to the
JetBrains Marketplace (0.1.0). Plugin `major.minor` tracks the bundled toolchain's spec.

## 2026-07-09 … earlier — the adoption floor

- **The PR-native gate** — `adopt/candor.yml` runs the engine over compiled bytecode and turns the
  `--gate-json` verdict into **SARIF** (`integrations/github/candor-sarif`), so violations show inline on
  the PR diff and in the Security tab, on the exact line a boundary is crossed. `candor-init.sh` vendors a
  pinned reporter so CI is immune to upstream churn; one pin source drives both the init scan and the gate.
- **`.candor/config`** (SPEC §3.4) supported across the adopt path; the AS-EFF-005 baseline ratchet wired
  into the gate.
- **The effects-fingerprint** (`fingerprint/`) — a deterministic effects-fingerprint SVG, now with a
  hermetic determinism test and CI.
- **The agent-loop** — the Claude Code Stop hook (`integrations/claude-code/`) closes the edit-time
  feedback loop (scan → diff the gained effects + blast radius → block on a violation), with hover
  provenance and the whatif action over LSP.
- **`TESTING.md`** — the family test standards (two layers, fail-closed negative tests, anti-fabrication
  twins, byte-identity-gated refactors, mandatory red-then-green regression tests).

Per-commit detail: the repo's git history and `BACKLOG.md`.
