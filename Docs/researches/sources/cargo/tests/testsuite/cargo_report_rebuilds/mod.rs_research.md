# Research: sources/cargo/tests/testsuite/cargo_report_rebuilds/mod.rs

    ## Purpose
    - Comprehensive behavioral tests for the unstable `cargo report rebuilds` command.
- The file covers channel gating, `-Z build-analysis` gating, missing-log handling, workspace scoping, rebuild attribution, cascading rebuilds, session selection, and error validation for malformed session IDs.

    ## Important APIs/Data Structures
    - `cargo_process(...)` drives Cargo commands outside a specific project directory when global log discovery matters.
- `cargo_test_support::project()` and `basic_manifest(...)` create disposable workspaces, while `paths::log_file(...)` addresses generated analysis logs directly.
- Fluent helpers such as `.masquerade_as_nightly_cargo(&["build-analysis"])`, `.env("CARGO_BUILD_ANALYSIS_ENABLED", "true")`, `.change_file(...)`, `.with_status(...)`, and `.with_stderr_data(...)` encode the assertions.

    ## Control Flow
    - Each `#[cargo_test]` is independent: it builds a small project, optionally runs `check -Zbuild-analysis` to create logs, mutates source files when rebuilds are needed, and finally invokes `cargo report rebuilds`.
- The mid-file scenarios (`basic_rebuild`, `with_dependencies`, `multiple_root_causes`, `shared_dep_cascading`) check that the report classifies rebuilt, cached, and new units plus root causes and impact counts correctly.
- The tail scenarios (`outside_workspace`, `with_manifest_path`, `with_session_id`, `session_id_not_found`, `invalid_session_id_format`) verify log selection rules and CLI validation around explicit session picking.

    ## Dependencies
    - Depends on `crate::prelude::*`, `crate::utils::cargo_process`, and several `cargo_test_support` helpers.
- Also depends on Cargo’s build-analysis log format and the filesystem location returned by `paths::log_file(...)`.

    ## Integration Points
    - Integrates the report command with prior `cargo check -Zbuild-analysis` executions by reading the logs those builds emit.
- Exercises workspace-root inference, `--manifest-path`, and direct session-id selection, so it touches both CLI parsing and persisted analysis data.

    ## Risks
    - The suite is timestamp and snapshot sensitive because it inspects human-readable report text containing session ids and log-derived counts.
- It also assumes the nightly-only `build-analysis` machinery and log schema stay compatible with the checked-in expectations.

    ## Test/Build Signals
    - Expected failures return status 101 with exact explanatory stderr.
- Successful cases emit structured stderr sections such as `Session:`, `Status:`, `Rebuild impact:`, and root-cause listings that must match the snapshots.
