# Research: sources/cmake/Modules/CMakeTestCSharpCompiler.cmake

## Purpose
- Checks that the selected C# compiler can compile a minimal managed program and persists the resulting compiler metadata file.

## Important APIs/Data Structures
- Uses `CMAKE_CSharp_COMPILER_WORKS`, `CSharp_TEST_WAS_RUN`, and `__CMAKE_CSharp_COMPILER_OUTPUT`.
- Generates `${CMAKE_PLATFORM_INFO_DIR}/CMakeCSharpCompiler.cmake` from `CMakeCSharpCompiler.cmake.in`.

## Control Flow
- Forced-compiler mode returns success immediately.
- Otherwise the module clears old cache results, emits a custom `CHECK_START` message because the language name does not map cleanly to `PrintTestCompilerStatus`, and `try_compile`s a minimal C# `Main`.
- On failure it prints a fatal error with compiler output; on success it optionally prints `works`, configures the compiler-info file, and includes it.

## Dependencies
- Depends on `CMakeTestCompilerCommon`, `try_compile`, and the `CMakeCSharpCompiler.cmake.in` template.

## Integration Points
- Runs during `enable_language(CSharp)` and provides the generated platform-info file used later by project generation.

## Risks
- No ABI or feature probing occurs here, so the check is intentionally narrower than the C/C++ compiler tests.
- Forced mode again trusts the caller completely.

## Test/Build Signals
- Success is represented by `CMAKE_CSharp_COMPILER_WORKS` and the configured compiler metadata file.
- Failure is an immediate fatal error that includes the `try_compile` output.
