# Research: sources/cargo/crates/xtask-build-man/src/main.rs

## Purpose
Builds man pages for `mdman` and Cargo documentation assets. It is a workspace utility that discovers markdown sources and invokes the `mdman` package in multiple output modes.

## Important APIs/Data Structures
Key functions are `main`, `build_mdman`, `build_cargo`, `cwd_to_workspace_root`, and `build_man`. The main data structures are arrays of source paths, output format/destination pairs, and extra CLI arguments for link generation.

## Control Flow
`main` runs `build_mdman` then `build_cargo`. `build_mdman` changes to the workspace root and converts one `mdman.md` source into `md`, `txt`, and `man` outputs. `build_cargo` scans `src/doc/man` for `cargo*.md` files, configures command-specific URL/manpage link arguments, and then reuses `build_man`. `build_man` loops over output formats, spawns `cargo run --package mdman -- ...`, and exits the process on any non-success status.

## Dependencies
Uses only standard library modules: `fs`, `io`, `PathBuf`, `process::Command`, and `process::exit`. It depends operationally on the `mdman` package being runnable through Cargo.

## Integration Points
Sits between markdown/manpage sources and the generated documentation outputs under `src/doc/src/commands`, `src/doc/man/generated_txt`, and `src/etc/man`. It also assumes Cargo's workspace layout relative to `CARGO_MANIFEST_DIR`.

## Risks
The tool hardcodes workspace-relative paths and output destinations, so directory layout changes would break it. It also aborts the whole process on the first failed conversion, which is simple but coarse-grained.

## Test/Build Signals
Success is indicated by each `cargo run --package mdman` invocation returning a successful status for all requested formats. Its stderr logging makes failures visible in CI or release tooling.
