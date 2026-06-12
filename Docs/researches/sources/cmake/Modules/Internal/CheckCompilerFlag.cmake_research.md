# Research: sources/cmake/Modules/Internal/CheckCompilerFlag.cmake

## Purpose
This internal module implements the higher-level `CMAKE_CHECK_COMPILER_FLAG` function that checks whether a compiler flag is accepted using the shared `check_source_compiles` infrastructure.

## Important APIs/Data Structures
- Includes `Internal/CheckFlagCommonConfig`, `Internal/CheckSourceCompiles`, and `CMakeCheckCompilerFlagCommonPatterns`.
- Function: `CMAKE_CHECK_COMPILER_FLAG(_lang _flag _var)`.
- Optional output argument: `OUTPUT_VARIABLE`.
- Temporary inputs: `CMAKE_REQUIRED_DEFINITIONS`, common fail regex lists, generated source snippets from shared helpers.

## Control Flow
The function parses optional arguments, initializes language-specific probe settings through `cmake_check_flag_common_init`, injects the candidate flag into `CMAKE_REQUIRED_DEFINITIONS`, gathers common compiler-failure regexes, and delegates the actual compile test to `cmake_check_source_compiles`. If the caller requested an output variable, it returns the raw output. It then runs `cmake_check_flag_common_finish` to restore shared state.

## Dependencies
- Depends on the internal helper modules it includes, plus the standard check-source-compiles machinery.

## Integration Points
- Used by internal CMake logic that wants the shared compiler-flag-check behavior without exposing the public module interface directly.
- Complements, rather than replaces, the lower-level direct-execution helper in `CMakeTryCompilerOrLinkerFlag.cmake`.

## Risks
- Because it uses global-ish variables like `CMAKE_REQUIRED_DEFINITIONS`, correct init/finish behavior in the shared helpers is essential.
- Actual semantics depend heavily on the included helper modules, not this wrapper.

## Test/Build Signals
- Success or failure is encoded in the caller’s result variable.
- When requested, the raw compiler output is returned to aid debugging of rejected flags.
