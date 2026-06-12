# Research: sources/cargo/tests/testsuite/script/mod.rs

## Purpose
This module file registers the `script` testsuite subtree by exposing the Cargo-facing and rustc/frontmatter-facing submodules.

## Important APIs/Data Structures
- `mod cargo;`
- `mod rustc;`

## Control Flow
There is no runtime logic. Rust test discovery enters this module, then loads the two sibling modules so their `#[cargo_test]` and `#[test]` functions become part of the testsuite build.

## Dependencies
- Rust module system only.
- Indirectly depends on `cargo.rs` and `rustc.rs` existing and compiling.

## Integration Points
- Serves as the namespace boundary for `tests/testsuite/script`.
- Ensures both Cargo integration tests and rustc frontmatter fixture tests are compiled together under one subtree.

## Risks
- Minimal local risk, but renaming or moving sibling files without updating this module would silently drop coverage from the test build.

## Test/Build Signals
- The signal is binary: if either submodule fails to compile or is omitted, the script testsuite shape changes immediately.
- No direct assertions exist in this file.
