# Research: sources/gcc/gcc/rust/util/rust-dir-owner.h

## Purpose
This header declares a helper for resolving whether a Rust source filename corresponds to an owned subdirectory name.

## Important APIs/data structures
- `bool get_file_subdir(const std::string &filename, std::string &subdir);`

## Control flow
- No executable logic is present here.
- The top comment frames the function specifically around “non-mod-rs and mod-rs file differentiation.”

## Dependencies
- Includes `rust-system.h`.

## Integration points
- Public interface for `rust-dir-owner.cc`.
- Likely used by module-search and file-loading code to derive child-directory names from file names.

## Risks
- The contract is terse; callers need the implementation to know that `mod.rs`, `lib.rs`, and `main.rs` are treated specially.

## Test/build signals
- No tests or assertions appear in the header.
