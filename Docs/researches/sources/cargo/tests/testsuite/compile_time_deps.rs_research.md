# Research: sources/cargo/tests/testsuite/compile_time_deps.rs

**Purpose**

This file is the focused test suite for `cargo check --compile-time-deps`, an unstable Cargo mode that should build only dependencies needed at compile time. It verifies gating on stable Cargo, inclusion of proc-macro and build dependencies, exclusion of normal runtime-only dependencies, and target-sensitive behavior for tests.

**Important APIs/Data Structures**

- `project()` constructs miniature package graphs with path dependencies, workspaces, proc-macros, build scripts, and dev-dependencies.
- `masquerade_as_nightly_cargo(&["compile-time-deps"])` is required for all successful uses of the flag.
- Assertions rely on exact stderr build logs to prove which packages compiled and which did not.
- `p.read_file("check-script-output")` confirms that build scripts executed when build dependencies were considered compile-time relevant.

**Control Flow**

The first test fails fast on stable-channel usage. The remaining tests build progressively richer graphs: a normal dependency that should not compile, a proc-macro graph where proc-macro dependencies do compile, a build-dependency chain where the root build script runs, an indirect compile-time dependency through another crate's build script, and a `--tests` case showing dev-dependency proc-macros are only compiled when the selected targets require them.

**Dependencies**

- Test harness prelude.
- `cargo_test_support::{project, str}` only; this file is intentionally narrow and does not depend on the larger config or registry helpers.

**Integration Points**

- Covers nightly feature gating and the CLI unstable-option plumbing.
- Exercises Cargo target selection logic for main targets versus `--tests` and `--all-targets`.
- Interacts with proc-macro compilation, build-script execution, and dependency graph traversal.

**Risks**

- The semantics of "compile-time dependency" are easy to broaden accidentally; these tests would catch regressions where normal runtime dependencies compile when they should not.
- The file encodes target-selection subtleties, especially around proc-macro packages and dev-dependencies, so scheduler or graph-pruning refactors can break expectations without obvious user-facing errors.
- One test relies on a side-effect file from `build.rs`, making it sensitive to changes in working-directory or sandbox behavior.

**Test/Build Signals**

- Negative gating signal: stable Cargo must emit a channel error and exit 101.
- Positive signals are sparse `[COMPILING]` lines naming only the expected crates and `[FINISHED]` completion lines.
- The build-dependency case adds a filesystem signal: `check-script-output` must contain `build script run`.
