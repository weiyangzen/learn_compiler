# Research: sources/cmake/Modules/CMakeDetermineCompiler.cmake

## Purpose
This shared support module implements the reusable primitives behind language-specific compiler discovery: candidate reordering, path resolution for user-specified compilers, and sysroot probing for GNU-like tools.

## Important APIs/Data Structures
- Macro `_cmake_find_compiler(lang)`: builds `CMAKE_<lang>_COMPILER_LIST`, prefers vendors matching already-enabled languages, adds hint paths from existing compilers, and searches with `find_program`.
- Macro `_cmake_find_compiler_path(lang)`: normalizes a preset compiler path or list, extracts `CMAKE_<lang>_COMPILER_ARG1`, and synchronizes the cache with an absolute path if found.
- Function `_cmake_find_compiler_sysroot(lang)`: runs `-print-sysroot` on GNU/LCC compilers and validates the result before exporting `CMAKE_<lang>_COMPILER_SYSROOT`.

## Control Flow
- `_cmake_find_compiler` first inspects enabled languages, then rebuilds candidate order from reference-language vendor preferences, platform-preferred names, and the remaining list with duplicates removed.
- Search order prefers directories containing already-found compilers, then on certain Windows command-line generators searches PATH per-directory, then performs ordinary discovery, and finally checks any language-specific fallback paths.
- `_cmake_find_compiler_path` handles the special case where the compiler value is a semicolon-separated command plus arguments.

## Dependencies
- Uses core commands like `find_program`, `cmake_path`, `get_property`, and `execute_process`.
- Consumed by nearly every language-specific determine module in this work item.

## Integration Points
- Common dependency for C, CXX, CUDA, CSharp, and ASM compiler-detection modules.
- Bridges information from already-enabled languages into later language discovery.

## Risks
- Compiler-list reordering is subtle and can change which vendor is chosen in mixed-toolchain setups.
- Handling compiler-as-list values is necessary but easy to get wrong if callers expect raw strings.
- Sysroot detection is intentionally conservative and ignores suspicious results like `/`.

## Test/Build Signals
- No explicit tests.
- Signals are correct compiler discovery and normalized compiler cache entries in the language-specific determine modules that call these helpers.
