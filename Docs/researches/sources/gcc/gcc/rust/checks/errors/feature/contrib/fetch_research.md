# Research: sources/gcc/gcc/rust/checks/errors/feature/contrib/fetch

## Purpose
This helper script downloads upstream Rust feature-definition source files used to regenerate GCC Rust's local feature table.

## Important APIs/Data Structures
- Hardcodes `RUST_VERSION="1.49.0"`.
- Builds `URL_TEMPLATE` under the Rust GitHub repository's `compiler/rustc_feature/src`.
- Expects exactly one output path argument and writes to it with `wget -O`.

## Control Flow
- Validates argument count.
- Constructs the raw GitHub URL prefix for the chosen Rust tag.
- Downloads `accepted.rs`, `active.rs`, and `removed.rs` into one destination file.

## Dependencies
- Requires `/bin/sh`, `wget`, and network access to GitHub.

## Integration Points
- Used by the makefile target `build/download.rs`.
- Feeds the parser/lexer extraction toolchain defined in the same `contrib` directory.

## Risks
- The pinned Rust version can become stale relative to newer compiler behavior.
- The script assumes the upstream file layout and raw URL scheme remain stable.
- Combining multiple Rust source files into one output relies on the downstream parser tolerating the merged form.

## Test/Build Signals
- Successful download of `build/download.rs` is the main signal.
- Failures will surface as missing or malformed input for the parser build stage.
