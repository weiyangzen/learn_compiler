# Research: sources/cmake/Modules/CMakeTestCXXCompiler.cmake

## Purpose
- Confirms that the selected C++ compiler can compile and link, records ABI data, detects language features, and persists compiler metadata.

## Important APIs/Data Structures
- Uses `CMAKE_CXX_COMPILER_WORKS`, `CMAKE_CXX_ABI_COMPILED`, `CMAKE_CXX_ABI_FILES`, `CMAKE_CXX_SCAN_FOR_MODULES`, `__CMAKE_CXX_COMPILER_OUTPUT`, and the generated `CMakeCXXCompiler.cmake`.
- Shares status and target-type helpers from `CMakeTestCompilerCommon`.

## Control Flow
- Forced mode returns success immediately.
- Otherwise the module saves and possibly overrides `CMAKE_TRY_COMPILE_TARGET_TYPE`, clears old cache state, runs ABI detection, and skips the dedicated smoke test if ABI compilation already worked.
- During the direct smoke test it temporarily disables `CMAKE_CXX_SCAN_FOR_MODULES`, compiles a minimal C++ translation unit that rejects accidental C compilers, restores the saved module-scan state, and on success proceeds to feature detection and compiler-info generation.

## Dependencies
- Depends on `CMakeTestCompilerCommon`, `CMakeDetermineCompilerABI.cmake`, `CMakeDetermineCompilerSupport.cmake`, and `CMakeCXXCompiler.cmake.in`.

## Integration Points
- Part of `enable_language(CXX)` and therefore upstream of all C++ target generation and feature evaluation.

## Risks
- The temporary `CMAKE_CXX_SCAN_FOR_MODULES` override is manually managed, so future edits must preserve restoration paths carefully.
- Forced-compiler mode skips all real validation.

## Test/Build Signals
- Positive signals are `CMAKE_CXX_COMPILER_WORKS`, the generated compiler-info file, and any ABI companion includes.
- Failure produces `CHECK_FAIL` plus a fatal error containing the `try_compile` log.
