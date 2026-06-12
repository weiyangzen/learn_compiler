# Research: sources/cargo/tests/testsuite/collisions.rs

**Purpose**

This file tests Cargo's handling of output filename collisions. Rather than trying to forbid every collision class, it documents where Cargo warns, where docs should only be generated once, and where duplicate builds from features, profiles, sources, or roots must not panic or produce incorrect docs.

**Important APIs/Data Structures**

- `project`, `basic_manifest`, and `Package::publish()` build local and registry-backed collision scenarios.
- `cross_compile::alternate()` plus `cross_compile_disabled()` gate target-specific doc tests.
- Most assertions use snapshot stderr matching to verify warning text and the exact path Cargo reports as colliding.
- Some doc tests verify generated HTML presence directly in `target/doc/...`.

**Control Flow**

The early tests create obvious binary or dylib collisions in workspaces and artifact export mode, then assert that Cargo emits warnings rather than hard errors. The later half pivots to `cargo doc`, where the logic is more subtle: duplicate versions, host/target feature splits, profile splits, path-vs-registry duplicates, cross-target docs, and root-vs-dependency collisions should avoid duplicate documentation or tolerate known path-sharing bugs while still completing successfully.

**Dependencies**

- Test harness prelude.
- Cross-compile utilities from `crate::utils::cross_compile`.
- Cargo test support project and registry helpers.
- `std::env` for platform DLL name expectations.

**Integration Points**

- Exercises Cargo target naming for libs, examples, bins, and docs.
- Hits `--artifact-dir`, workspace example resolution, and `cargo doc`'s duplicate-unit filtering.
- Depends on resolver behavior for duplicate versions and host/target rebuild splits.
- Uses proc-macro packages to force host-side builds that can collide with target-side units.

**Risks**

- Several tests explicitly encode known Cargo bugs and warning text; behavior changes here may be intended fixes, but they will still fail snapshots.
- The doc pipeline has multiple deduplication paths; regressions can surface as extra warnings, missing docs, or duplicate docs depending on source/profile/feature combinations.
- Parallel builds are intentionally serialized with `-j=1` in collision-heavy cases to avoid OS-specific write races obscuring the semantic warning being tested.

**Test/Build Signals**

- Primary signal is `[WARNING] output filename collision ...` or ``[WARNING] `--artifact-dir` filename collision ...`` with detailed note/help text.
- Positive doc cases assert absence of warnings and presence of specific HTML files like `doc/common_dep/fn.f.html`.
- Successful completions still end with `[FINISHED]` and `[GENERATED]`, proving collisions remain non-fatal in the covered scenarios.
