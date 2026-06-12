# Research: sources/cargo/tests/testsuite/cargo_remove/workspace/in/Cargo.toml

    ## Purpose
    - Virtual-workspace root manifest for the `cargo remove` workspace case.
- It exists to expose a shared `[workspace.dependencies]` entry that a member package inherits via `workspace = true`.

    ## Important APIs/Data Structures
    - Contains only a `[workspace]` table with one member, `my-package`.
- Defines `[workspace.dependencies] semver = "0.1.0"`, which the member uses as an inherited build dependency.

    ## Control Flow
    - Cargo parses this file as the root of the template workspace before the test targets a member package for dependency removal.
- The file itself is not rewritten unless workspace-level dependency preservation logic goes wrong.

    ## Dependencies
    - Referenced indirectly by `workspace/mod.rs` through `Project::from_template`.
- Semantically paired with `my-package/Cargo.toml`, which consumes the workspace dependency.

    ## Integration Points
    - Exercises Cargo’s understanding of virtual workspace roots and inherited dependency declarations.
- Acts as the root context needed for `--package my-package` resolution in the sibling test.

    ## Risks
    - A bug in inherited-dependency handling could accidentally delete or rewrite the shared workspace table.
- The manifest is tiny, so small format changes can be disproportionately visible in snapshot comparisons.

    ## Test/Build Signals
    - Success is defined by the sibling test keeping the workspace valid after the member’s dependency is removed.
- Cargo should still treat `semver` as a workspace-level declaration even if one consumer stops using it.
