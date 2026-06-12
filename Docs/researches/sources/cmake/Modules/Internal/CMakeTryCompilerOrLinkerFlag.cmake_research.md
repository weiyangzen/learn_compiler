# Research: sources/cmake/Modules/Internal/CMakeTryCompilerOrLinkerFlag.cmake

## Purpose
This internal helper probes whether a compiler or linker flag is accepted without using `try_compile()`, avoiding recursion in code paths where `try_compile()` itself would be unsafe.

## Important APIs/Data Structures
- Function: `CMAKE_TRY_COMPILER_OR_LINKER_FLAG(lang flag result)`.
- Optional args: `SRC_EXT`, `COMMAND_PATTERN`, `FAIL_REGEX`, `OUTPUT_VARIABLE`.
- Cache result variable: `<result>` stored as `INTERNAL`.
- Uses common patterns from `CMakeCheckCompilerFlagCommonPatterns`.

## Control Flow
The function first short-circuits if the result variable is already defined, then rejects unsupported languages outside `C`, `CXX`, `Fortran`, and `ASM`. It chooses a source extension, writes a tiny source file under `CMakeTmp`, substitutes the requested flag into a command pattern, and directly invokes the compiler under a controlled locale. A non-zero exit code or any output matching built-in/common/custom failure regexes marks the flag unsupported and stores `FALSE` in the cache; otherwise it caches `TRUE`.

## Dependencies
- Includes `CMakeCheckCompilerFlagCommonPatterns`.
- Depends on `CMAKE_<lang>_COMPILER` and `CMAKE_BINARY_DIR`/`CMAKE_FILES_DIRECTORY`.
- Uses `file(WRITE)` and `execute_process`.

## Integration Points
- Serves internal flag-probing code paths that cannot safely recurse into `try_compile()`.
- Complements the higher-level `CheckCompilerFlag.cmake` interface.

## Risks
- The function documentation is broader than the actual language allowlist.
- Direct compiler invocation may not reflect all toolchain wrapper semantics that `try_compile()` would capture.
- Results are cached, so environment/toolchain changes require clearing the cache variable to re-probe.

## Test/Build Signals
- Success stores an internal cache boolean and stays silent.
- Failure can optionally return raw compiler output via `OUTPUT_VARIABLE` and logs a configure message describing unsupported-language calls or failed probes.
