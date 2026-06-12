# Research: sources/cmake/Source/Modules/CheckCXXLinkerFlag.cmake

## Purpose
Provides `check_cxx_linker_flag(...)`, a small compatibility wrapper for testing whether a C++ linker flag is accepted.

## Important APIs/Data Structures
- Exposes one function: `check_cxx_linker_flag(_flag _var)`.
- Uses `CheckCXXSourceCompiles` and `CMakeCheckCompilerFlagCommonPatterns`.
- Switches between `CMAKE_REQUIRED_LIBRARIES` and `CMAKE_REQUIRED_LINK_OPTIONS` depending on the running CMake version.

## Control Flow
The function installs the candidate flag into the appropriate `CMAKE_REQUIRED_*` variable, normalizes locale-related environment variables to `C`, fetches shared compiler-flag failure patterns, and compiles a trivial `int main()` translation unit. It restores the original locale environment afterwards and exports the result variable back to the caller scope.

## Dependencies
- Includes `CheckCXXSourceCompiles`.
- Includes `CMakeCheckCompilerFlagCommonPatterns`.
- Depends on `CMAKE_VERSION` for backward-compatible behavior.

## Integration Points
Modules and project logic can use this helper to gate linker flags the same way compile-flag checks are gated elsewhere in CMake.

## Risks
The check uses compilation of a dummy source, so it only approximates real project link behavior. It also temporarily mutates process environment variables, which is safe in normal single-threaded configure flow but is still global state.

## Test/Build Signals
The module is self-validating during configure because it returns a boolean cache/result variable. Useful regression signals are behavior on pre-3.14 vs newer CMake and locale-insensitive parsing of compiler diagnostics.
