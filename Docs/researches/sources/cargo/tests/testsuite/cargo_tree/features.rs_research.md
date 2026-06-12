# Research: sources/cargo/tests/testsuite/cargo_tree/features.rs

    ## Purpose
    - Targeted regression suite for `cargo tree -e features`.
- The scenarios cover optional dependencies, default-features suppression, namespaced features, interdependent workspace crates, slash syntax (`dep/feat`), inactive target activation, and public-edge feature reporting.

    ## Important APIs/Data Structures
    - `Package` and `Dependency` are used to build synthetic crates with optional dependencies and nontrivial feature graphs.
- `project()` assembles both single-package and workspace fixtures, and assertions are captured with `.with_stdout_data(str![...])` or nightly feature gating for public-edge cases.
- The file also uses Cargo CLI flags like `--features`, `-i`, and nightly-only edge/public options to stress feature traversal.

    ## Control Flow
    - Each test publishes or writes a small feature graph, runs `cargo tree -e features` with different selectors, and snapshots the resulting annotated feature tree.
- The first half emphasizes how features are enabled through dependencies (`dep_feature_various`, `graph_features_ws_interdependent`, `slash_feature_name`, `features_enables_inactive_target`).
- The later tests focus on public-edge handling, including cases where no features are involved and cases where transitive/public CLI behavior should be reflected in the rendered output.

    ## Dependencies
    - Imports `crate::prelude::*`, `project()`, registry builders, and `str!` snapshot helpers.
- Depends on Cargo’s feature resolver, workspace modeling, and tree feature-edge renderer.

    ## Integration Points
    - Integrates the tree command with Cargo feature semantics such as default features, optional dependency activation, and workspace-local feature interpretation.
- Also reaches into unstable public-edge reporting, which ties the file to evolving feature-gating behavior.

    ## Risks
    - Feature trees are easy to perturb with resolver changes, so snapshot churn is expected when Cargo feature semantics evolve.
- The suite intentionally mixes stable and unstable behaviors, increasing maintenance burden across toolchain changes.

    ## Test/Build Signals
    - Passing behavior is exact stdout matching for each requested feature-tree shape.
- Nightly/public-edge scenarios additionally prove that gated CLI options produce the expected expanded feature edges.
