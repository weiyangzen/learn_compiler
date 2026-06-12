# Research: sources/cargo/tests/testsuite/cargo_tree/edge_kind/mod.rs

    ## Purpose
    - Constructs a dense synthetic graph to validate `cargo tree --edges=features` output across normal, build, and dev dependency kinds.
- The fixture is intentionally verbose so the rendered tree can demonstrate how feature edges coexist with package edges and different dependency classes.

    ## Important APIs/Data Structures
    - `Package::new(...).dep(...).build_dep(...).dev_dep(...).publish()` is used repeatedly to create three parallel dependency families (`normal_*`, `build_*`, `dev_*`).
- The root manifest defines optional dependencies, features, build-dependencies, and dev-dependencies; the test then uses `snapbox::cmd::Command::cargo_ui()` and `file!` snapshots to assert output.

    ## Control Flow
    - The test publishes all synthetic packages, builds a root package whose default feature activates `normal_a`, and runs `cargo tree --edges=features` from the project root.
- All assertions are encoded in the stored stdout and stderr snapshots, which capture how Cargo interleaves feature activation and dependency-kind sections.

    ## Dependencies
    - Imports `crate::prelude::*`, `project()`, `Package`, and `file!`.
- Depends on Cargo’s feature-edge rendering and on a large registry fixture graph assembled inline.

    ## Integration Points
    - Exercises the integration between feature activation, optional dependency selection, and dependency-kind partitioning in the tree command.
- The root manifest’s `default = ["foo"]` and `foo = ["dep:normal_a"]` feature chain is the entry point that ties the synthetic graph together.

    ## Risks
    - Because the entire assertion lives in snapshots, the Rust source gives little localized signal if only one sub-branch changes.
- The breadth of published synthetic packages makes the fixture harder to edit safely than the smaller tree tests.

    ## Test/Build Signals
    - Pass condition is an exact UI snapshot match for `cargo tree --edges=features`.
- A regression would typically appear as misplaced sections, missing feature edges, or incorrect deduplication in the rendered tree.
