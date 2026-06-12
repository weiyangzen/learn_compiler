# Research: sources/cargo/tests/testsuite/cargo_test/no_keep_going/mod.rs

    ## Purpose
    - Single-case regression test around `cargo test --keep-going` behavior.
- The file is intentionally narrow: it stands up a minimal fixture project and asserts that the command fails with the expected stderr snapshot.

    ## Important APIs/Data Structures
    - `Project::from_template(current_dir!().join("in"))` copies the listed fixture into a disposable workspace.
- `snapbox::cmd::Command::cargo_ui()` runs the CLI under test, while `file!` and `str!` define the snapshot expectations.
- The assertion checks `.code(1)` instead of success, making the nonzero exit part of the contract.

    ## Control Flow
    - `case()` creates the temporary project, sets its root as the current directory, invokes `cargo test --keep-going`, and asserts the exact failure output.
- Unlike the help tests, this case does not compare rewritten files; all behavioral meaning lives in the exit code and stderr snapshot.

    ## Dependencies
    - Imports `crate::prelude::*`, `cargo_test_support::Project`, `current_dir`, `file`, and `str`.
- Relies on the local `in/` fixture directory and the sibling `stderr.term.svg` snapshot asset.

    ## Integration Points
    - Exercises a specific CLI path for `cargo test` using the same UI harness employed by other Cargo integration tests.
- The file integrates with fixture templating rather than building the project in Rust code line by line.

    ## Risks
    - Because the exact diagnostic text is externalized into a snapshot, the Rust file alone does not explain the failure semantics.
- The minimal fixture means the test may miss interactions between `--keep-going` and multi-target or multi-package test execution.

    ## Test/Build Signals
    - Expected pass condition is exit code 1, empty stdout, and an exact `stderr.term.svg` match.
- Any change in command acceptance or diagnostic wording will fail the test immediately.
