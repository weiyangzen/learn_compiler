# Research: sources/cargo/tests/testsuite/check.rs

    ## Purpose
    - Main regression suite for the `cargo check` command.
- It covers successful and failing compilation, proc-macro/custom-derive support, cache interactions between `check` and `build`, workspace package selection, target filters, wrapper environment variables, manifest-key diagnostics, fixable diagnostics, artifact-dir behavior, and several lock/wrapper edge cases.

    ## Important APIs/Data Structures
    - `project()`, `basic_manifest(...)`, `basic_bin_manifest(...)`, and `git::new(...)` create a wide range of package/workspace fixtures.
- `Package` publishes registry crates where needed, while `assert_e2e`, `tools`, and `exe` support deeper end-to-end assertions and wrapper tooling.
- The file also uses standard-library formatting helpers (`fmt::Write`) for generated sources and numerous Cargo fluent assertions such as `.with_status(...)`, `.with_stderr_data(...)`, `.with_stderr_contains(...)`, and environment/wrapper configuration methods.

    ## Control Flow
    - The first third establishes baseline command semantics: successful and failing checks, proc-macro derivations, and the relationship between `check`, `build`, and artifact caching.
- The middle sections broaden into workspace and target behavior (`check_all*`, virtual manifests, excludes, target-selection tests, short message format, proc macros, keep-going, wrapper handling, and recursion stress).
- The final third focuses on diagnostics and filesystem side effects: manifest `project` key warnings/errors, git manifests, fixable warnings in bins/tests/examples/benches/workspaces, unused manifest keys, versionless packages, pkgid query strings, and artifact-dir locking/output rules.

    ## Dependencies
    - Imports `crate::prelude::*`, utility helpers, registry/git fixture support, and snapshot/assertion machinery from `cargo_test_support`.
- Depends on Cargo’s compiler invocation pipeline, workspace planner, wrapper environment handling, and artifact-directory semantics.

    ## Integration Points
    - This file is the central integration layer between Cargo’s front-end `check` command and nearly every subsystem it touches: resolver, rustc invocation, workspace selection, diagnostics, wrappers, and artifact management.
- Many tests intentionally pair `cargo check` with `cargo build`, `cargo rustc`, `cargo test`, or git/path setups to ensure `check` composes correctly with neighboring Cargo behaviors.

    ## Risks
    - Because the suite is huge and snapshot-heavy, benign output changes or toolchain churn can trigger many updates at once.
- Some scenarios depend on platform/tool availability or on subtle rustc wrapper behavior, which can be brittle across environments.

    ## Test/Build Signals
    - Success paths usually assert `[CHECKING]` and `[FINISHED]` progress output or the absence of unexpected recompilation.
- Failure paths assert status 101 with targeted compiler/Cargo diagnostics, and several late tests additionally assert filesystem properties such as whether artifact directories receive output or locks.
