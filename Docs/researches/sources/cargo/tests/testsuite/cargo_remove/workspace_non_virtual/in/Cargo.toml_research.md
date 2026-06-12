# Research: sources/cargo/tests/testsuite/cargo_remove/workspace_non_virtual/in/Cargo.toml

    ## Purpose
    - Non-virtual workspace root that is also a package manifest for the `workspace_non_virtual` removal case.
- It combines root-package metadata and workspace membership so the test can verify Cargo edits the correct package section without confusing workspace context.

    ## Important APIs/Data Structures
    - Contains `[workspace]` with member `my-member` plus `[workspace.dependencies] semver = "0.1.0"`.
- Also defines a root `[package]` named `my-package`, explicit `[[bin]]`, inherited build dependency `semver = { workspace = true }`, runtime dependencies, dev-dependencies, and features.
- This dual role makes the file both workspace coordinator and target manifest for the removal command.

    ## Control Flow
    - Cargo loads the root as both the selected package and workspace owner.
- During the sibling test, `cargo remove --package my-package --build semver` must edit the root package stanza while preserving workspace membership and shared dependency tables.

    ## Dependencies
    - Consumed by the `workspace_non_virtual/mod.rs` driver through `Project::from_template`.
- The companion `my-member` package keeps the root from degenerating into a single-package project.

    ## Integration Points
    - Exercises non-virtual workspace semantics, package selection, and inherited dependency removal in one manifest.
- Validates Cargo’s ability to distinguish workspace-level declarations from root-package dependency keys.

    ## Risks
    - This shape is easy to mishandle because the same file owns both workspace and package state.
- As in the virtual workspace fixture, duplicate `semver` names across sections increase the chance of removing the wrong entry.

    ## Test/Build Signals
    - Passing behavior is that only the root package build-dependency entry disappears in the rewritten snapshot.
- The workspace should remain valid and still include `my-member` after the command runs.
