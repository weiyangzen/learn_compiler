# Research: sources/cargo/tests/testsuite/cargo_test/no_keep_going/in/Cargo.toml

    ## Purpose
    - Minimal fixture manifest for the `cargo test --keep-going` scenario.
- Its stripped-down package definition keeps the test centered on CLI behavior and diagnostics instead of dependency resolution.

    ## Important APIs/Data Structures
    - Defines only `[package]` metadata for crate `foo` on edition 2015.
- The lack of explicit targets means Cargo falls back to the default library path `src/lib.rs`.

    ## Control Flow
    - The sibling test copies this manifest into a temporary project and immediately invokes `cargo test --keep-going` there.
- No manifest mutation occurs; the file simply anchors the fixture package shape.

    ## Dependencies
    - Consumed by `Project::from_template` in `no_keep_going/mod.rs`.
- Paired with an empty `src/lib.rs` so the project layout is valid.

    ## Integration Points
    - Provides the package metadata required for the command-line diagnostic path under test.
- Intentionally avoids unrelated dependencies so the stderr snapshot reflects CLI semantics rather than build noise.

    ## Risks
    - Because the fixture is tiny, it does not explore how `--keep-going` interacts with richer target graphs or test failures.
- Any future default-target inference changes could subtly change the shape of the command execution.

    ## Test/Build Signals
    - The parent test expects the command to exit with status 1 and emit the checked-in stderr snapshot.
- This manifest contributes only the minimum build signal needed to reach that diagnostic path.
