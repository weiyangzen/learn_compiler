# Research: sources/cargo/tests/testsuite/mock-std/library/compiler_builtins/Cargo.toml

## Purpose
This manifest defines a mock `compiler_builtins` crate for sysroot-related Cargo tests, including the `links` key needed to simulate native-link metadata.

## Important APIs/Data Structures
- `[package]` identity for crate `compiler_builtins`, version `0.1.0`, edition `2018`.
- `links = "compiler-rt"` declares a native-link name.

## Control Flow
Cargo reads this manifest, recognizes it as a crate with a build script and a `links` value, and uses that information when resolving build-script metadata.

## Dependencies
- Depends on Cargo's build-script and `links` handling rather than Rust crate dependencies.

## Integration Points
This crate pairs with `build.rs` to emulate the real `compiler_builtins` crate's native metadata behavior inside the mock sysroot.

## Risks
The `links` key is central to the fixture. If Cargo's handling of `links` or build-script metadata changes, this mock crate may stop matching the intended production shape.

## Test/Build Signals
Successful interpretation of the `links` field and build-script metadata is the main signal; the crate itself is otherwise minimal.
