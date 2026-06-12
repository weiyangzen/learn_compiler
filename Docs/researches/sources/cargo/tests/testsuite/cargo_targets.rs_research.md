# Research: sources/cargo/tests/testsuite/cargo_targets.rs

    ## Purpose
    - Focused regression tests for Cargo target selection and target-name validation behavior.
- The file checks two narrow scenarios: warning when requested target filters match nothing, and warning on Windows-reserved binary names.

    ## Important APIs/Data Structures
    - `project()` constructs throwaway manifests for each case, and `str!` stores the expected stderr snapshots.
- `cfg!(windows)` selects the platform-specific expectation for the reserved-name test.
- The tests drive Cargo through `p.cargo("check ...")` and assert stderr text directly.

    ## Control Flow
    - `warn_unmatched_target_filters()` builds a crate whose library disables test and bench targets, then runs `cargo check --tests --bins --examples --benches` to verify Cargo emits a no-op warning.
- `reserved_windows_target_name()` creates a binary named `con` and branches on host OS to assert either a warning-plus-build on Windows or a normal build elsewhere.

    ## Dependencies
    - Imports `crate::prelude::*`, `cargo_test_support::project`, and `cargo_test_support::str`.
- Depends on platform detection through `cfg!(windows)` and on Cargo’s target enumeration logic.

    ## Integration Points
    - Exercises how Cargo maps manifest target metadata to CLI target filters and platform-specific validation.
- Provides direct coverage for diagnostics that front-end users would see when selecting nonexistent targets or using invalid Windows names.

    ## Risks
    - Platform-specific branching means behavior changes on Windows can be missed on Unix and vice versa.
- Because the tests assert full stderr blocks, even minor wording changes in diagnostics will require snapshot updates.

    ## Test/Build Signals
    - Passing signals are exact warning messages followed by a normal `[FINISHED]` line.
- The unmatched-filter case specifically expects Cargo to describe the request as a no-op rather than failing outright.
