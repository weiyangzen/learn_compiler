# Research: sources/cmake/Modules/CMakeTestCCompiler.cmake

## Purpose
- Verifies that the selected C compiler can compile and link a minimal program, records ABI information, and persists the learned compiler metadata.

## Important APIs/Data Structures
- Reads and writes `CMAKE_C_COMPILER_WORKS`, `CMAKE_TRY_COMPILE_TARGET_TYPE`, `CMAKE_C_ABI_COMPILED`, `CMAKE_C_ABI_FILES`, and the generated platform-info file `CMakeCCompiler.cmake`.
- Reuses `PrintTestCompilerStatus`, `PrintTestCompilerResult`, `__TestCompiler_setTryCompileTargetType`, and `__TestCompiler_restoreTryCompileTargetType` from `CMakeTestCompilerCommon`.

## Control Flow
- If the compiler is forced, the module trusts the user and returns immediately.
- Otherwise it temporarily adjusts `CMAKE_TRY_COMPILE_TARGET_TYPE`, clears stale cache results, runs `CMAKE_DETERMINE_COMPILER_ABI`, and skips the minimal-source test when ABI probing already succeeded.
- If a direct test is still needed, it `try_compile`s a tiny C program that rejects accidental C++ compilers, emits a fatal error on failure, then performs compiler-feature detection, configures `CMakeCCompiler.cmake`, includes any ABI companion files, and restores saved state.

## Dependencies
- Depends on `CMakeTestCompilerCommon`, `CMakeDetermineCompilerABI.cmake`, `CMakeDetermineCompilerSupport.cmake`, and the `CMakeCCompiler.cmake.in` template.

## Integration Points
- This is part of the `enable_language(C)` pipeline and feeds generated compiler metadata to all later C target generation.

## Risks
- Forced-compiler mode bypasses validation entirely.
- Success of the ABI probe suppresses the dedicated “hello world” test, so ABI success is treated as sufficient proof of compiler viability.

## Test/Build Signals
- Positive signals include `CMAKE_C_COMPILER_WORKS=TRUE`, configured `CMakeCCompiler.cmake`, and any included ABI metadata files.
- Negative signals are explicit `CHECK_FAIL` output and a fatal error that embeds the failing `try_compile` output.
