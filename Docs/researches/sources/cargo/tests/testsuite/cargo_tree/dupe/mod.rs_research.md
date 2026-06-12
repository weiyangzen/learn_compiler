# Research: sources/cargo/tests/testsuite/cargo_tree/dupe/mod.rs

    ## Purpose
    - Specialized tests for duplicate-elision behavior in `cargo tree`.
- The two cases compare default duplicate collapsing with the deprecated `--all` spelling that now aliases `--no-dedupe` behavior via a warning.

    ## Important APIs/Data Structures
    - `cargo_test_support::registry::Package` publishes a simple `a -> b -> c` graph plus a direct `b` dependency from the root package.
- `project()` builds the consumer crate, and the tests drive Cargo either through `snapbox::cmd::Command::cargo_ui()` or `p.cargo(...)`.
- `file!` and `str!` snapshot the expected stdout/stderr content.

    ## Control Flow
    - `case()` runs plain `cargo tree` from the project root and asserts deduplicated output plus the companion stderr snapshot.
- `all_flag()` reruns the same graph with `cargo tree --all` and expects a warning that the flag has changed meaning and may be removed.

    ## Dependencies
    - Imports `crate::prelude::*`, project/build helpers, registry fixture builders, and snapshot helpers.
- Relies on a deterministic three-node registry graph to make duplicate output easy to reason about.

    ## Integration Points
    - Exercises the CLI surface around deduplication semantics and flag migration.
- Connects `cargo tree` output rendering with warning emission for deprecated or renamed options.

    ## Risks
    - The `--all` coverage is tied to transitional wording that may legitimately change as the deprecation evolves.
- Because the graph is tiny, it validates duplicate markers but not more complex duplicate scenarios with features or targets.

    ## Test/Build Signals
    - Passing signals are exact stdout/stderr snapshot matches for both the default and `--all` invocations.
- The second case specifically requires a warning steering users toward `--no-dedupe` or `--workspace`.
