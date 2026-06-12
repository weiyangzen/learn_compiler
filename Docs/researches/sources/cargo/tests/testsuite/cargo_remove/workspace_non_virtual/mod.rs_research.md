# Research: sources/cargo/tests/testsuite/cargo_remove/workspace_non_virtual/mod.rs

    ## Purpose
    - Drives the `cargo remove` scenario for removing an inherited build-dependency from the root package of a non-virtual workspace.
- It validates that ``cargo remove --package my-package --build semver`` mutates the templated fixture as expected and leaves the resulting project tree matching the checked-in UI output.

    ## Important APIs/Data Structures
    - `cargo_test_support::registry::init()` and `registry::Package::new(...).publish()` seed a fake registry with the versions referenced by the fixture.
- `Project::from_template(current_dir!().join("in"))` materializes the listed fixture into a temporary workspace.
- `snapbox::cmd::Command::cargo_ui()` runs Cargo, while `assert_ui().subset_matches(...)` compares the rewritten tree against the local `out/` snapshot.

    ## Control Flow
    - The test publishes the needed packages, creates the temporary project from `in/`, and sets the workspace root as the current directory.
- It then runs ``cargo remove --package my-package --build semver``, asserts status 0 with empty stdout, checks stderr against `stderr.term.svg`, and finally verifies the rewritten files against `out/`.

    ## Dependencies
    - Imports `crate::prelude::*`, `cargo_test_support::Project`, `compare::assert_ui`, `current_dir`, `file`, and `str`.
- Relies on the local ``workspace_non_virtual/in/`` fixture directory and its sibling `out/` expectation tree.

    ## Integration Points
    - Exercises Cargo’s dependency-table editing logic, fake-registry resolution, and snapshot comparison helpers in one end-to-end flow.
- The test is tightly coupled to the exact manifest shape provided by the sibling fixture files.

    ## Risks
    - The case is snapshot-driven, so benign formatting changes in stderr or the rewritten manifest tree can fail it.
- The published registry versions use `+my-package` metadata, which makes the fixture precise but also couples the test to exact synthetic package identities.
- The root manifest plays two roles at once, so the test is sensitive to Cargo confusing workspace metadata with package metadata during edits.

    ## Test/Build Signals
    - The command must succeed, emit no stdout, and match the exact `stderr.term.svg` snapshot.
- The final filesystem state must be a subset match of the checked-in `out/` directory.
