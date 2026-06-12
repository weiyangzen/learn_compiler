# Research: sources/cargo/crates/cargo-util-terminal/Cargo.toml
## Purpose
- Declares the crate metadata and dependency surface for `cargo-util-terminal`, Cargo's terminal-rendering support crate.

## Important APIs/data structures
- Package metadata identifies crate name `cargo-util-terminal`, version `0.1.0`, edition/workspace inheritance, and MSRV `1.95`.
- Core dependencies are rendering- and capability-oriented: `annotate-snippets`, `anstream`, `anstyle`, `anstyle-hyperlink`, `anstyle-progress`, `supports-hyperlinks`, and `supports-unicode`.
- Serialization helpers `serde` and `serde_json` are included for JSON output paths.
- Platform-specific dependencies add `libc` on Unix and `windows-sys` console/filesystem APIs on Windows.

## Control flow
- `Cargo.toml` has no runtime control flow, but the target-specific dependency tables select different low-level terminal implementations per platform.
- Workspace-inherited metadata keeps policy like edition, license, repository, and lints centralized.

## Dependencies
- Strongly coupled to the implementation in `src/lib.rs`, `src/shell.rs`, and `src/style.rs`.
- The Windows dependency enables console-width and console-handle code paths; Unix relies on `libc` ioctls.

## Integration points
- Defines the build contract for any crate linking Cargo's terminal abstraction.
- The dependency mix shows the crate is responsible for ANSI styling, hyperlinks, term-progress integration, snippet rendering, and machine-readable JSON emission.

## Risks
- MSRV and dependency versions are part of the operational contract for consumers in the workspace.
- Platform feature selection in `windows-sys` is easy to under-specify; missing flags would break only platform-specific builds.

## Test/build signals
- No test target declarations here; build signals come from successful compilation of platform-specific shell code.
- Workspace lint inheritance indicates policy enforcement happens at the workspace level rather than per-crate overrides.
