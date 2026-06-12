# Research: sources/cmake/Modules/CMakeTestOBJCXXCompiler.cmake

## Purpose
- Confirms Objective-C++ compiler viability, records ABI metadata, runs feature detection, and writes the persistent compiler-info file.

## Important APIs/Data Structures
- Tracks `CMAKE_OBJCXX_COMPILER_WORKS`, `CMAKE_OBJCXX_ABI_COMPILED`, `CMAKE_OBJCXX_ABI_FILES`, `__CMAKE_OBJCXX_COMPILER_OUTPUT`, and generated `CMakeOBJCXXCompiler.cmake`.

## Control Flow
- Forced mode exits immediately.
- Otherwise the module follows the standard saved-target-type and ABI-probe pattern, skipping the dedicated smoke test when ABI compilation succeeded.
- The direct test compiles a file that requires both `__cplusplus` and `__OBJC__`, then on success performs compiler-support detection, writes `CMakeOBJCXXCompiler.cmake`, includes ABI metadata files, and restores temporary state.

## Dependencies
- Depends on `CMakeTestCompilerCommon`, `CMakeDetermineCompilerABI.cmake`, `CMakeDetermineCompilerSupport.cmake`, and `CMakeOBJCXXCompiler.cmake.in`.

## Integration Points
- Used in `enable_language(OBJCXX)` before generator rule emission for Objective-C++ sources.

## Risks
- Same trust assumptions as the other compiler-test modules: forced mode bypasses checks, ABI success suppresses the smoke test.

## Test/Build Signals
- Success is indicated by `CMAKE_OBJCXX_COMPILER_WORKS`, a generated compiler-info file, and optional ABI includes.
- Failure is a fatal configure-time diagnostic with embedded compile output.
