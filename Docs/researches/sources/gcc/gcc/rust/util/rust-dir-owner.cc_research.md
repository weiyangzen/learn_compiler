# Research: sources/gcc/gcc/rust/util/rust-dir-owner.cc

## Purpose
This file implements a filename helper used to decide whether a Rust source file “owns” a sibling subdirectory under Rust’s module file-layout conventions.

## Important APIs/data structures
- `bool get_file_subdir(const std::string &filename, std::string &subdir)`.

## Control flow
- The function first rejects standard module-root filenames `mod.rs`, `lib.rs`, and `main.rs`.
- It then rejects any filename shorter than three characters or not ending in `.rs`.
- For accepted `*.rs` filenames, it strips the suffix and writes the basename into `subdir`, returning `true`.

## Dependencies
- Includes `rust-system.h` and `rust-dir-owner.h`.

## Integration points
- Supports module loading and filesystem discovery logic, especially when choosing between `foo.rs` and `foo/`-style ownership conventions.

## Risks
- The logic is purely lexical and does not inspect real filesystem state.
- Returning `false` for non-`.rs` names treats them as “not directory owners,” which may be fine for Rust source discovery but is easy to misread from the comment.

## Test/build signals
- No selftests are present.
- The implementation is small enough that module-loader tests should be sufficient to validate it.
