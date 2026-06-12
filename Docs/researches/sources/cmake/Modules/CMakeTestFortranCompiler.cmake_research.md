# Research: sources/cmake/Modules/CMakeTestFortranCompiler.cmake

## Purpose
- Validates the Fortran compiler, captures ABI information, distinguishes Fortran 90 support from plain Fortran 77 capability, and writes the persistent compiler-info file.

## Important APIs/Data Structures
- Tracks `CMAKE_Fortran_COMPILER_WORKS`, `CMAKE_Fortran_ABI_COMPILED`, `CMAKE_Fortran_COMPILER_SUPPORTS_F90`, `CMAKE_Fortran_ABI_FILES`, and generated `CMakeFortranCompiler.cmake`.
- Uses both `CMakeFortranCompilerABI.F90` and `CMakeFortranCompilerABI.F` to probe modern and legacy Fortran support.

## Control Flow
- Forced mode trusts the caller and exits.
- Otherwise it clears stale cache state, tries ABI detection with an F90 source first, and falls back to a Fortran 77 ABI test if needed.
- If no ABI probe succeeded, it compiles a minimal Fortran program, then separately runs a Fortran 90 feature test using a `do while` construct, normalizes the boolean result into `0` or `1`, writes `CMakeFortranCompiler.cmake`, includes ABI companion files, and leaves the learned support variables in scope.

## Dependencies
- Depends on `CMakeTestCompilerCommon`, `CMakeDetermineCompilerABI.cmake`, ABI source templates, and `CMakeFortranCompiler.cmake.in`.

## Integration Points
- Used during `enable_language(Fortran)` and informs both later build rules and feature checks about Fortran 90 support.

## Risks
- The F90 support test is syntax-based and intentionally minimal, so it does not validate broader standard-library or module support.
- Success of ABI probing short-circuits the dedicated smoke test, following the same trust pattern as the C/C++ modules.

## Test/Build Signals
- Positive signals include `CMAKE_Fortran_COMPILER_WORKS`, `CMAKE_Fortran_COMPILER_SUPPORTS_F90`, configured compiler metadata, and any ABI includes.
- Failures are surfaced as fatal errors with embedded `try_compile` output.
