# Research: sources/cargo/tests/testsuite/minimal_versions.rs

## Purpose
This file verifies that `cargo generate-lockfile -Zminimal-versions` selects the earliest compatible dependency version rather than the newest matching one.

## Important APIs/Data Structures
- `Package::new(...).publish()`: publishes multiple versions of the same crate into the test registry.
- `project()` with inline manifest text: creates the package whose lockfile is under test.
- `p.cargo("generate-lockfile -Zminimal-versions")`: invokes the unstable CLI path.
- `.masquerade_as_nightly_cargo(&["minimal-versions"])`: enables the unstable feature in the test harness.
- `p.read_lockfile()`: returns lockfile contents for string-based assertions.

## Control Flow
The test publishes `dep` versions `1.0.0` and `1.1.0`, creates a package depending on `dep = "1.0"`, runs lockfile generation with minimal-version resolution enabled, checks the stderr summary for "earliest compatible version", and finally asserts that the produced lockfile does not contain `1.1.0`.

## Dependencies
- `crate::prelude::*` for the cargo test harness.
- `cargo_test_support::{project, str}` for fixture creation and snapshot matching.
- `cargo_test_support::registry::Package` for mock registry versions.

## Integration Points
This file targets Cargo's resolver behavior, lockfile generation, unstable feature gating, and human-facing progress output for minimal-version selection.

## Risks
The test only covers a simple single-dependency case, so more complex feature-resolution or transitive-resolution regressions would not be caught here. The stderr text expectation is also coupled to current wording.

## Test/Build Signals
Success is defined by a passing `generate-lockfile` command, an expected stderr summary, and a lockfile content check proving the lower compatible version was selected.
