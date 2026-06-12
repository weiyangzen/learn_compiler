# Research: sources/cargo/tests/testsuite/script/cargo.rs

## Purpose
This file is the main Cargo-side test suite for single-file package support behind `-Zscript`. It verifies that Cargo can treat a `.rs` file or shebang script as an ephemeral package, and that it rejects unsupported manifest or workspace combinations consistently.

## Important APIs/Data Structures
- `ECHO_SCRIPT`: canonical fixture used by many tests to observe `arg0`, argv forwarding, and executable naming.
- `cargo_test_support::project()`: builds isolated test projects with inline script files.
- `Execs`-style fluent assertions through `p.cargo(...).with_stdout_data(...).with_stderr_data(...)`.
- `Package` and `basic_manifest`: used for dependency and manifest-oriented scenarios.

## Control Flow
The file is organized as many focused `#[cargo_test]` cases. Early tests cover direct execution, path resolution, stable/nightly gating, and plugin precedence. Middle sections validate manifest parsing, edition warnings, rebuild behavior, config handling, argv forwarding, and package-name normalization. Later sections cover embedded-manifest restrictions, workspace isolation, command coverage through `--manifest-path`, unsupported operations like `package`/`publish`, and non-filesystem inputs such as Linux `memfd`.

## Dependencies
- `crate::prelude::*` for test macros and assertion helpers.
- `cargo_test_support` project scaffolding, registry fixtures, and string normalization helpers.
- Platform gates for Unix, Windows, and Linux-specific behavior.

## Integration Points
- Exercises Cargo’s manifest-command detection, embedded manifest parser, and command dispatch.
- Cross-checks interaction with registry resolution, lockfile generation, target directory placement, and workspace discovery.
- Uses `masquerade_as_nightly_cargo(&["script"])` to simulate the unstable feature gate.

## Risks
- High behavioral surface area: name sanitization, workspace membership, and command routing can regress independently.
- Many assertions depend on exact diagnostics and normalized paths, so message churn may require synchronized fixture updates.
- Platform-specific branches mean Windows/Linux divergence can hide bugs.

## Test/Build Signals
- Success cases assert compile, run, test, metadata, tree, and manifest-read output.
- Failure cases assert status `101` with specific errors for missing `-Zscript`, forbidden manifest keys, invalid target names, unsupported commands, and dependency misuse.
- Rebuild and lockfile tests check persistence behavior rather than only command exit status.
