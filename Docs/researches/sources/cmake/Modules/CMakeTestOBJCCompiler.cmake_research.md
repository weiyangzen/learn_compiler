# Research: sources/cmake/Modules/CMakeTestOBJCCompiler.cmake

## Purpose
- Validates the Objective-C compiler, captures ABI metadata, detects compiler features, and persists the compiler-info file.

## Important APIs/Data Structures
- Uses `CMAKE_OBJC_COMPILER_WORKS`, `CMAKE_OBJC_ABI_COMPILED`, `CMAKE_OBJC_ABI_FILES`, `__CMAKE_OBJC_COMPILER_OUTPUT`, and generated `CMakeOBJCCompiler.cmake`.
- Reuses shared helpers from `CMakeTestCompilerCommon`.

## Control Flow
- Forced mode returns early.
- Otherwise the module applies the standard saved/override `CMAKE_TRY_COMPILE_TARGET_TYPE` pattern, clears stale cache state, runs ABI detection with an Objective-C source, and skips the explicit smoke test when ABI probing succeeded.
- The fallback smoke test compiles a minimal file that rejects C++ and non-Objective-C compilers, then performs compiler-support detection, writes `CMakeOBJCCompiler.cmake`, includes ABI files, and restores saved state.

## Dependencies
- Depends on `CMakeTestCompilerCommon`, `CMakeDetermineCompilerABI.cmake`, `CMakeDetermineCompilerSupport.cmake`, and `CMakeOBJCCompiler.cmake.in`.

## Integration Points
- Part of `enable_language(OBJC)` and needed before Objective-C targets can be generated reliably.

## Risks
- The same ABI-success-short-circuit behavior applies here as in the C/C++ modules.
- Forced mode skips all real validation.

## Test/Build Signals
- Positive signals are `CMAKE_OBJC_COMPILER_WORKS`, generated compiler metadata, and optional ABI includes.
- Failures produce explicit fatal diagnostics with `try_compile` output.
