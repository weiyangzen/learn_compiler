# Research: sources/cmake/Modules/CMakeTestRustCompiler.cmake

## Purpose
- Materializes the Rust compiler metadata file from a template and immediately includes it, without performing a dedicated smoke test in this module.

## Important APIs/Data Structures
- Configures `${CMAKE_PLATFORM_INFO_DIR}/CMakeRustCompiler.cmake` from `CMakeRustCompiler.cmake.in`.

## Control Flow
- The module only runs `configure_file(... @ONLY)` and then `include(...)` on the generated file.

## Dependencies
- Depends on a previously established Rust compiler context and on `CMakeRustCompiler.cmake.in`.

## Integration Points
- Acts as the Rust-language equivalent of persisting platform-info state during language enablement.

## Risks
- No direct validation occurs here, so correctness relies on earlier Rust compiler discovery and on the generated template contents.

## Test/Build Signals
- Success is indicated by a generated and includable `CMakeRustCompiler.cmake`.
