# Research: sources/cargo/tests/testsuite/cargo_tree/deps.rs

    ## Purpose
    - Primary dependency-graph regression suite for `cargo tree`.
- The file covers a very broad matrix: simple graphs, virtual workspaces, deduplication, renamed dependencies, different source kinds, features, target filters, dependency kinds, inversion, formatting, duplicates, proc-macro handling, depth limiting, pruning, public/private edges, and cycle reporting.

    ## Important APIs/Data Structures
    - `make_simple_proj()` is the local helper that seeds a reusable registry/project graph for many baseline assertions.
- `cargo_test_support::registry::Package` and `Dependency` create synthetic registry graphs using `.dep`, `.build_dep`, `.dev_dep`, `.feature_dep`, `.target_dep`, and `.publish()`.
- `project()`, `basic_manifest(...)`, `git::new(...)`, `rustc_host()`, `cross_compile::alternate()`, and `switch_to_resolver_2(...)` supply path, git, target, and resolver variations for the tree command to inspect.

    ## Control Flow
    - Each `#[cargo_test]` builds an isolated dependency graph, runs one or more `cargo tree` invocations with different flags, and compares stdout snapshots.
- The early and middle portions of the file concentrate on structural rendering (`simple`, `virtual_workspace`, `dedupe_edges`, `filters_target`, `dep_kinds`, `invert`, `no_dedupe`, `duplicates`, `charset`, `format`).
- The later tests expand into advanced semantics such as resolver-2 feature locality, `--edges` validation, workspace depth handling, public-edge reporting, pruning, cyclic features, nested dev-dependency cycles, and proc-macro ordering.

    ## Dependencies
    - Imports `crate::prelude::*`, cross-compilation helpers, registry builders, manifest helpers, git fixture support, and host-target inspection helpers.
- Depends on Cargo’s tree renderer plus multiple fixture source kinds: registry packages, workspace paths, and git repositories.

    ## Integration Points
    - This file is the main integration point between Cargo’s resolver/model of the dependency graph and the human-readable `cargo tree` CLI output.
- It exercises package selection (`-p`), workspace scoping, target filtering, feature edge rendering, inversion, formatting templates, and pruning in combinations that reach deep into Cargo internals.

    ## Risks
    - The suite is inherently snapshot-heavy and spans many orthogonal features, so maintenance cost is high when output formatting or resolver details change.
- Because it simulates diverse graph topologies with synthetic registry state, subtle fixture mistakes can invalidate many downstream expectations at once.

    ## Test/Build Signals
    - Successful tests emit exact stdout trees, often with dedupe markers like `(*)`, dependency-kind headers, or formatted edge annotations.
- Some negative scenarios instead assert warnings or errors, for example when unknown edge kinds are requested or when ambiguity must be reported.
