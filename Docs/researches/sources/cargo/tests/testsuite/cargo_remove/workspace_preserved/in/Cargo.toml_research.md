# Research: sources/cargo/tests/testsuite/cargo_remove/workspace_preserved/in/Cargo.toml

    ## Purpose
    - Virtual-workspace root for the `workspace_preserved` case.
- It declares the shared workspace dependency that must survive because another member still consumes it after the selected package is edited.

    ## Important APIs/Data Structures
    - Contains `[workspace] members = ["my-package", "my-other-package"]`.
- Defines `[workspace.dependencies] semver = "0.1.0"` as shared inherited state across members.

    ## Control Flow
    - Cargo parses this as the workspace root, then the sibling test edits only `my-package`.
- The root file should remain semantically unchanged because `my-other-package` still references the shared dependency.

    ## Dependencies
    - Consumed via `Project::from_template` by `workspace_preserved/mod.rs`.
- Paired with both member manifests, one of which intentionally continues to inherit `semver`.

    ## Integration Points
    - Tests preservation logic for `[workspace.dependencies]` when at least one consumer remains.
- Acts as the coordination point for package selection and inherited dependency tracking.

    ## Risks
    - A simplistic cleanup algorithm could delete the workspace dependency once the targeted member drops it, breaking the other package.
- Because the root file is short, accidental formatting churn is visible in snapshots.

    ## Test/Build Signals
    - The parent test passes only if the workspace dependency is preserved in the final snapshot.
- The rewritten tree should still be valid for both members.
