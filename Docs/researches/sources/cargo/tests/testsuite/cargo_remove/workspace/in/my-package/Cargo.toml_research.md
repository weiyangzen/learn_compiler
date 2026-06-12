# Research: sources/cargo/tests/testsuite/cargo_remove/workspace/in/my-package/Cargo.toml

    ## Purpose
    - Member-package manifest used to test build-dependency removal inside a virtual workspace.
- The manifest is intentionally populated with normal, build, and dev dependencies so the command must edit the exact inherited build-dependency entry.

    ## Important APIs/Data Structures
    - Defines a binary package with `[[bin]]` pointing at `src/main.rs`.
- Stores `semver = { workspace = true }` under `[build-dependencies]` while also declaring a distinct runtime `semver = "0.1"` under `[dependencies]`.
- Includes additional dependencies and a `std` feature table to verify Cargo preserves unrelated manifest structure.

    ## Control Flow
    - The sibling test copies this file into a temporary workspace and runs `cargo remove --package my-package --build semver` from the workspace root.
- Cargo should delete only the inherited build-dependency key and leave the runtime dependency plus other tables untouched.

    ## Dependencies
    - Depends on the workspace root manifest for inherited dependency resolution.
- Also depends on the empty `src/main.rs` so Cargo recognizes a valid binary target.

    ## Integration Points
    - Integrates member-level manifest editing with workspace inheritance semantics.
- The duplicate `semver` spelling across sections is the core edge case the sibling test is asserting.

    ## Risks
    - Removing the wrong `semver` entry would silently change package semantics while still producing a syntactically valid manifest.
- Workspace inheritance syntax is sensitive to Cargo feature evolution, so fixture maintenance matters.

    ## Test/Build Signals
    - The sibling Rust test compares the rewritten member manifest against the checked-in `out/` tree.
- A passing run demonstrates Cargo can surgically remove the build-dependency without corrupting the rest of the member manifest.
