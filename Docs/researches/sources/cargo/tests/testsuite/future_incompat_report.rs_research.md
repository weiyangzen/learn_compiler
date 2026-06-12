# Research: sources/cargo/tests/testsuite/future_incompat_report.rs

## Purpose
This file tests Cargo's future incompatibility reporting workflow: how builds record future-incompat warnings, when Cargo prints summary/help text, and how `cargo report future-incompatibilities` retrieves and filters stored reports. The suite is intentionally insulated from real future-incompat lint churn by forcing rustc to treat an ordinary lint as future-incompatible.

## Important APIs/Data Structures
- `FUTURE_EXAMPLE` and `FUTURE_OUTPUT` are the core test fixtures: a stable code snippet that triggers `unused_variables`, and a loose output matcher for the warning text.
- `local_project()` and `dependency_project()` are reusable fixture builders for the two main report origins: warnings in the root crate and warnings in a dependency crate.
- `Project::cargo(...)` again provides the execution surface, usually combined with `.env("RUSTFLAGS", "-Zfuture-incompat-test")` to activate rustc's special testing mode.
- `write_config_toml(...)` from `super::config` is the local integration hook for testing `[future-incompat-report]` config frequency settings.
- Many tests inspect Cargo's generated report ID handling by parsing stderr, then feeding `--id` and `--package` back into `cargo report future-incompatibilities`.
- The stored-report concept itself is the important internal data structure exposed by the file: reports are addressed by numeric IDs, may contain multiple packages, and support filtered display by package coordinate.

## Control Flow
The file starts by defining the stable lint fixture and two project constructors, then moves through increasingly detailed report behaviors.

The first scenarios validate baseline report generation. `incompat_in_local_crate` and `incompat_in_dependency` run a build that emits future-incompat warnings, then verify both the summary message Cargo shows during the build and the full text retrieved later with `cargo report future-incompatibilities --id 1`. The dependency case also checks that the report includes actionable advice such as contacting maintainers, repository links, and `[patch]` guidance.

The next block covers gating and frequency policy. `no_gate_future_incompat_report` confirms the feature is stable from Cargo's perspective, while `test_zero_future_incompat`, `test_single_crate`, and `test_multi_crate` exercise summary emission with zero warnings, a single affected crate, and multiple affected crates across several commands (`build`, `check`, `rustc`, `test`). This section also proves that config frequency `always` and `never` alter whether the warning summary is shown, and that explicit `--future-incompat-report` overrides a suppressing config.

The final tests focus on report retrieval behavior and edge cases. `color` checks terminal color handling, `bad_ids` validates errors for absent, malformed, and unknown IDs, `suggestions_for_updates` verifies advisory text for newer versions and maintainers, and `correct_report_id_when_cached` guards against an off-by-one bug when the report was already cached from a previous run.

## Dependencies
- `crate::prelude::*` provides the test framework.
- `cargo_test_support::{Project, basic_manifest, project, str}` provides project creation and output assertion helpers.
- `cargo_test_support::registry::Package` is used whenever the suite needs published dependencies with specific metadata or newer versions.
- `super::config::write_config_toml` is the only cross-test-module helper and is essential for config-frequency coverage.
- Rust's standard string and UTF-8 handling is used directly in `test_multi_crate` when extracting a generated report ID from command stderr.

## Integration Points
- The suite integrates with rustc's `-Zfuture-incompat-test` behavior through `RUSTFLAGS`; without that hook, the test matrix would depend on real future-incompatible lints.
- It exercises Cargo command-line surfaces: `check --future-incompat-report`, `report future-incompatibilities`, `--id`, and `--package`.
- It validates Cargo's config-file parsing for `[future-incompat-report] frequency`.
- Registry metadata integration matters in the dependency tests because repository URLs and available updates are reflected back into the help text.
- The cached-report tests imply integration with Cargo's per-workspace or per-target report persistence layer, even though the underlying storage is only observed indirectly through commands and IDs.

## Risks
- The suite depends heavily on exact help/report prose. Any intentional UX rewrite in Cargo's advisory text, bullet formatting, or note wording will cause broad snapshot churn.
- The strategy of using `-Zfuture-incompat-test` is robust against lint churn, but it also means the suite tests Cargo's report plumbing more than the exact semantics of real future-incompat classifications.
- ID-based behavior is stateful. If report caching or ID allocation changes, failures may reflect storage policy changes rather than broken command routing.
- The test that parses `--id` by splitting stderr on spaces assumes a specific formatting shape for the note text.

## Test/Build Signals
- Build-time signals are the presence or absence of summary warnings such as "the following packages contain code that will be rejected by a future version of Rust".
- Retrieval-time signals are stdout snapshots from `cargo report future-incompatibilities`, including the introductory explanation, per-package sections, and optional update/maintainer guidance.
- Negative cases use status codes and error messages for malformed IDs, unknown IDs, and absent reports.
- Config behavior is validated by asserting both positive and negative output conditions, especially whether summary text is suppressed when frequency is `never`.
