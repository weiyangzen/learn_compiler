# Research: sources/cmake/Modules/CMakeTestISPCCompiler.cmake

## Purpose
- Performs ABI-based validation for the ISPC compiler and persists its compiler-info file.

## Important APIs/Data Structures
- Tracks `CMAKE_ISPC_COMPILER_WORKS`, `CMAKE_ISPC_ABI_COMPILED`, `CMAKE_ISPC_ABI_FILES`, and the generated `CMakeISPCCompiler.cmake`.
- Forces `CMAKE_TRY_COMPILE_TARGET_TYPE` to `STATIC_LIBRARY` during probing.

## Control Flow
- Forced mode exits immediately with success.
- Otherwise the module includes shared compiler-test helpers, forces a static-library try-compile mode, runs `CMAKE_DETERMINE_COMPILER_ABI` with `CMakeISPCCompilerABI.ispc`, and treats ABI success as proof the compiler works.
- It then configures and includes `CMakeISPCCompiler.cmake`, includes ABI companion files if pointer-size information is available, and restores the saved try-compile target type.

## Dependencies
- Depends on `CMakeTestCompilerCommon`, `CMakeDetermineCompilerABI.cmake`, `CMakeISPCCompiler.cmake.in`, and the ISPC ABI source.

## Integration Points
- Used in the `enable_language(ISPC)` path before project generation for ISPC targets.

## Risks
- There is no separate smoke test after ABI probing, so ABI success is fully trusted.
- No compiler-feature detection step is present, making this module narrower than the C/C++/CUDA/HIP variants.

## Test/Build Signals
- Success is represented by `CMAKE_ISPC_COMPILER_WORKS`, the generated compiler metadata, and optional ABI includes.
