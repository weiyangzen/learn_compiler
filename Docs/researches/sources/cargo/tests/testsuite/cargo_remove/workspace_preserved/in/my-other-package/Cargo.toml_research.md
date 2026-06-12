# Research: sources/cargo/tests/testsuite/cargo_remove/workspace_preserved/in/my-other-package/Cargo.toml

    ## Purpose
    - Secondary workspace member whose manifest forces preservation of the shared workspace dependency.
- It exists specifically so removing `semver` from `my-package` does not justify removing the workspace-level `semver` declaration itself.

    ## Important APIs/Data Structures
    - Defines a binary package with standard dependencies and dev-dependencies.
- The crucial edge is `semver = { workspace = true }` under `[dev-dependencies]`, which keeps the workspace dependency live.
- The `std` feature table also references `semver/std`, so feature preservation matters alongside dependency preservation.

    ## Control Flow
    - Cargo reads the manifest when computing inherited dependency consumers for the workspace.
- This file is not the direct edit target in the sibling test, but its contents should prevent overly aggressive cleanup.

    ## Dependencies
    - Depends on the workspace root manifest for inherited `semver` resolution and on the sibling `src/main.rs` stub for target discovery.
- The rest of its dependencies mirror the other member to keep the fixture realistic.

    ## Integration Points
    - Integrates with Cargo’s workspace dependency liveness analysis.
- Provides the concrete reason the workspace-level `semver` entry must survive the command.

    ## Risks
    - If Cargo only inspects the targeted package, it may wrongly conclude the workspace dependency is unused.
- Because the inherited dependency sits in `[dev-dependencies]`, section-specific logic bugs are also possible.

    ## Test/Build Signals
    - Successful signaling comes from the final workspace snapshot still containing the shared dependency and this member staying unchanged.
- The parent test thereby proves preservation logic across multiple consumers.
