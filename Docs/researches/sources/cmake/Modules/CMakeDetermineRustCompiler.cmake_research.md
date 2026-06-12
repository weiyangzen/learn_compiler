# Research: sources/cmake/Modules/CMakeDetermineRustCompiler.cmake

## Purpose
This module enables Rust support for Ninja generators by locating the real `rustc` executable and recording it in a compiler snapshot file. It also handles the common `rustup` indirection case so later build logic talks to the underlying compiler directly.

## Important APIs/data structures
Key variables are `CMAKE_Rust_COMPILER_INIT`, `CMAKE_Rust_COMPILER_HINTS`, `CMAKE_Rust_COMPILER`, `RUSTC_REAL`, `RUSTC_FILENAME`, `RUSTUP_PATH`, `REAL_RUSTC`, and `CMAKE_Rust_COMPILER_WORKS`. The module writes `CMakeRustCompiler.cmake` at the end.

## Control flow
It first rejects non-Ninja generators, seeds compiler discovery with the default `rustc` name and a Cargo home hint, and calls the generic compiler finder. After resolving the executable it checks the real path and basename; if the compiler is actually a `rustup` symlink, it runs `rustup which rustc` and replaces the cache value with the concrete tool path, with a small `CTEST_REAL_HOME` workaround for tests. It then marks the compiler as working when present and writes the compiler snapshot file.

## Dependencies
The module depends on `CMakeDetermineCompiler.cmake`, the external `rustc` and optional `rustup` tools, and the `CMakeRustCompiler.cmake.in` template. It does not perform compiler-id probing or feature detection here.

## Integration points
The resolved compiler path is used by later Rust language support modules and by build generators that emit Rust compilation commands. Normalizing a `rustup` symlink to the underlying tool also stabilizes test and reconfigure behavior in environments where PATH changes over time.

## Risks
Generator support is intentionally narrow, so projects using other generators fail immediately even if a Rust toolchain is installed. The `rustup` branch assumes the helper executable sits next to the symlink and that `rustup which rustc` succeeds; if either assumption changes, Rust enablement stops at configuration time.

## Test/build signals
Success produces a non-empty `CMAKE_Rust_COMPILER`, sets `CMAKE_Rust_COMPILER_WORKS` to true, and writes `CMakeRustCompiler.cmake`. Failures are explicit fatal errors about unsupported generators or inability to resolve the real `rustc` path behind `rustup`.
