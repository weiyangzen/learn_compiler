# Research: sources/cmake/Modules/CMakeTestCompilerCommon.cmake

## Purpose
- Centralizes shared status-printing and `try_compile` target-type management for language-specific compiler test modules.

## Important APIs/Data Structures
- `PrintTestCompilerStatus(LANG)` emits a `CHECK_START` message using `CMAKE_<LANG>_COMPILER`.
- `PrintTestCompilerResult(TYPE MSG)` is a thin wrapper around `message`.
- `__TestCompiler_setTryCompileTargetType` and `__TestCompiler_restoreTryCompileTargetType` manage temporary use of `STATIC_LIBRARY` for problematic generators such as Green Hills MULTI.

## Control Flow
- The status/result helpers are direct wrappers.
- The target-type macros only intervene when `CMAKE_TRY_COMPILE_TARGET_TYPE` is unset and the generator matches `Green Hills MULTI`, recording a restoration sentinel when they modify state.

## Dependencies
- Depends on normal CMake messaging and generator variables.

## Integration Points
- Included by most `CMakeTest<LANG>Compiler.cmake` modules to keep diagnostics and try-compile workaround behavior consistent.

## Risks
- The generator-specific workaround is intentionally narrow; other generators with similar issues need separate handling.
- Because target-type helpers are macros, they mutate caller scope directly.

## Test/Build Signals
- Signals are indirect: standardized `CHECK_START` and result messages, plus correctly restored `CMAKE_TRY_COMPILE_TARGET_TYPE`.
