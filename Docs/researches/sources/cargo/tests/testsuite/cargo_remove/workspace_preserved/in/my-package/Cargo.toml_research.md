# Research: sources/cargo/tests/testsuite/cargo_remove/workspace_preserved/in/my-package/Cargo.toml

    ## Purpose
    - Primary edited member for the workspace-preservation scenario.
- It mirrors the virtual-workspace fixture by inheriting `semver` as a build-dependency, which is the specific key the command removes.

    ## Important APIs/Data Structures
    - Defines a binary package with `[build-dependencies] semver = { workspace = true }` and a separate runtime `semver = "0.1"` dependency.
- Also carries regular dependencies, dev-dependencies, and a `std` feature alias table so the edit must be surgical.

    ## Control Flow
    - The sibling test selects this package with `--package my-package` and removes the inherited build dependency.
- Cargo should rewrite only this member while leaving the shared workspace dependency intact for `my-other-package`.

    ## Dependencies
    - Depends on the root workspace manifest and on the sibling `src/main.rs` stub.
- Its structure intentionally parallels other cargo-remove fixtures so changes can be compared across workspace shapes.

    ## Integration Points
    - Acts as the direct mutation target whose edit should not cascade into deleting shared workspace state.
- The duplicate `semver` spelling across sections again tests Cargo’s ability to remove the correct key.

    ## Risks
    - The main risk is over-broad cleanup that removes workspace state still required by another member.
- As with the other fixtures, a wrong-table edit could remove the normal dependency instead of the inherited build dependency.

    ## Test/Build Signals
    - The parent snapshot must show this member updated while the workspace root remains preserved.
- That combination is the evidence that Cargo handled inherited dependency accounting correctly.
