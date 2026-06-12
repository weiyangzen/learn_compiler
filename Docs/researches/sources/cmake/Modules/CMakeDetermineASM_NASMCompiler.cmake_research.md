# Research: sources/cmake/Modules/CMakeDetermineASM_NASMCompiler.cmake

## Purpose
This module locates a NASM-compatible assembler (`nasm` or `yasm`), adds some Windows-specific search hints, and then delegates vendor/version detection and cache persistence to the shared ASM compiler module.

## Important APIs/Data Structures
- Seeds `CMAKE_ASM_NASM_COMPILER_LIST` with `nasm yasm`.
- When the compiler is not preset, populates `_CMAKE_ASM_NASM_COMPILER_PATHS` with registry and conventional installation locations.
- Sets `ASM_DIALECT` to `_NASM` and includes `CMakeDetermineASMCompiler`.

## Control Flow
- Only adds path hints when `CMAKE_ASM_NASM_COMPILER` is not already defined.
- Clears temporary search-path variables after delegation.

## Dependencies
- Depends on `CMakeDetermineASMCompiler.cmake`.

## Integration Points
- Paired with `CMakeASM_NASMInformation.cmake`.
- Helps Windows users discover NASM installations without needing explicit cache entries.

## Risks
- Search hints are Windows-centric and name-based; custom or nonstandard installs still require manual configuration.
- YASM compatibility is assumed at the interface level but may differ in edge behaviors.

## Test/Build Signals
- No built-in tests.
- Signal is successful discovery/identification of NASM or YASM and subsequent usable ASM_NASM rules.
