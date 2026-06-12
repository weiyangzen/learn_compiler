# Research: sources/cargo/tests/testsuite/cargo_report_sessions/mod.rs

    ## Purpose
    - Behavioral coverage for the unstable `cargo report sessions` command.
- The scenarios verify release-channel gating, nightly feature gating, missing-session diagnostics, workspace filtering, global listing outside a workspace, result limiting, and `--manifest-path` overrides.

    ## Important APIs/Data Structures
    - `cargo_process(...)` is used when the test wants session discovery independent of any specific project directory.
- `project()`, `basic_manifest(...)`, and `.change_file(...)` build and mutate small workspaces to generate multiple analysis sessions.
- Assertions rely on `.masquerade_as_nightly_cargo(&["build-analysis"])`, `.env("CARGO_BUILD_ANALYSIS_ENABLED", "true")`, `.with_status(...)`, and `.with_stderr_data(...)`.

    ## Control Flow
    - Early tests validate the command’s gating behavior before any logs exist.
- Middle tests run `check -Zbuild-analysis`, sometimes in loops, to produce one or more session logs and then invoke `cargo report sessions` with or without `--limit`.
- The file ends by comparing workspace-local filtering with explicit `--manifest-path` selection across two separate projects (`foo` and `bar`).

    ## Dependencies
    - Imports `crate::prelude::*`, `crate::utils::cargo_process`, and `cargo_test_support::{basic_manifest, project, str}`.
- Relies on the build-analysis logging feature and on Cargo storing logs in a place visible across test processes.

    ## Integration Points
    - Connects ordinary build commands to a later reporting command that enumerates generated session ids.
- Covers both workspace-scoped discovery and global log listing behavior when the current directory is outside any workspace.

    ## Risks
    - Session ids are time-derived, so the tests necessarily use wildcard snapshots rather than exact literals.
- Because the command reads shared log storage, cross-test pollution or changes in default log retention could affect expectations.

    ## Test/Build Signals
    - Failure cases return status 101 with messages like `no sessions found` or nightly-gating explanations.
- Successful cases print ordered session-id lists, and one scenario asserts the truncation hint `... and more (use --limit N to see more)` when the limit is smaller than the number of logs.
