# Research: sources/cargo/crates/semver-check/src/main.rs

## Purpose
Implements a doc-example runner for Cargo's semver reference chapter. It extracts fenced Rust blocks, splits them into before/after/example sections, checks formatting, and verifies whether examples should compile or run successfully against old and new crate versions.

## Important APIs/Data Structures
Key constants are `SEPARATOR` and `CRATE_NAME`. Important functions are `doit`, `run_test`, `check_formatting`, `compile`, `compile_check`, and `run_check`. The code treats each code block as four sections and uses `tempfile::TempDir` plus `rustc` and `rustfmt` subprocesses.

## Control Flow
`main` delegates to `doit` and exits nonzero on failure. `doit` scans a markdown file for ` ```rust ` blocks, strips hidden-line prefixes, splits each block into four parts, infers whether the example should succeed from a `MINOR` marker, and dispatches to `run_test`. `run_test` compiles the old crate, checks the example against it, compiles the new crate, then checks the example again for either success or expected failure. `compile_check` optionally extracts `// Error:` annotations before compiling and matches stderr against expectations, while `run_check` compiles and executes binaries to assert runtime success or failure.

## Dependencies
Uses standard fs/process/path APIs and `tempfile`. It assumes `rustc` and `rustfmt` are available in the environment.

## Integration Points
Connects documentation in `src/doc/src/reference/semver.md` to executable validation, acting as a regression test for both semantic compatibility guidance and formatting of embedded code blocks.

## Risks
The parser assumes each relevant code block has exactly four sections separated by a fixed marker string; malformed docs will fail hard. The tool is also sensitive to toolchain availability, binary naming, and compiler/rustfmt output details.

## Test/Build Signals
Its main signal is whether semver documentation examples still compile or fail as documented. `#![deny(warnings)]` is injected by default, so example drift that only produces warnings is also surfaced unless explicitly disabled.
