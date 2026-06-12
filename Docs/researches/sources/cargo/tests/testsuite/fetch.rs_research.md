# Research: sources/cargo/tests/testsuite/fetch.rs

## Purpose
This file is a compact test suite for the `cargo fetch` command. It verifies baseline no-op behavior for crates without dependencies, target-specific download selection with and without `--target`, and whether manifest warnings still surface during fetch.

## Important APIs/data structures
- `project()` builds minimal package fixtures.
- `Package::new(...).publish()` creates registry packages used as downloadable dependencies.
- `cross_compile::alternate()` and `rustc_host()` provide host and alternate target triples for target-specific dependency tests.
- `cross_compile_disabled()` gates tests that require a usable cross-compilation alternate target.
- `p.cargo("fetch")` and `p.cargo("fetch --target")` execute the command under different target-selection modes.
- `.with_stderr_data(...)`, `.with_stderr_contains(...)`, and `.with_stderr_does_not_contain(...)` are the assertion surface for download and warning behavior.

## Control flow
`no_deps` creates a trivial package with only local source files and asserts that `cargo fetch` emits no stderr when there is nothing to download.

`fetch_all_platform_dependencies_when_no_target_is_given` publishes two registry crates and places them behind host-specific and alternate-target dependency tables. Running bare `cargo fetch` should download both, proving that unspecified-target fetch is inclusive across platform-specific dependency sections.

`fetch_platform_specific_dependencies` repeats the same graph but invokes `cargo fetch --target <triple>` twice, once for the host and once for the alternate target, asserting that only the dependencies for the selected platform are downloaded each time.

`fetch_warning` confirms that manifest linting is still performed during fetch by introducing an unused key and checking that Cargo emits the expected warning summary.

## Dependencies
- Internal harness: `crate::prelude::*` and `crate::utils::cross_compile::disabled`.
- `cargo_test_support::registry::Package`.
- `cargo_test_support::{basic_manifest, cross_compile, project, str}` and `cargo_test_support::rustc_host`.

## Integration points
- Exercises Cargo's dependency graph selection for `[target.<triple>.dependencies]` during fetch.
- Depends on the cross-compilation test harness for alternate target discovery.
- Validates that fetch runs manifest validation/warning emission even though it does not build sources.
- Uses the dummy registry path, so it touches registry resolution and artifact download behavior rather than local path-only scenarios.

## Risks
- Cross-compilation-dependent tests are skipped when the environment cannot support them, reducing coverage on some builders.
- Assertions rely on download messages, which are sensitive to cache state; the harness likely isolates cache well enough, but the suite assumes deterministic first-download behavior.
- Coverage is intentionally narrow: it does not probe lockfile generation details, offline mode, or interaction with other commands.

## Test/build signals
- Success is inferred from absence of errors plus presence or absence of `[DOWNLOADED]` lines for specific packages.
- The target-selection tests use positive and negative stderr assertions, making dependency filtering explicit.
- The warning test confirms fetch participates in manifest validation by expecting both the unused-key warning and Cargo's aggregated warning summary.
