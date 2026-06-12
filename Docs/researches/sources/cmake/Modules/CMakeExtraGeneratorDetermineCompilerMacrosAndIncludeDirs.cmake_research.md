# Research: sources/cmake/Modules/CMakeExtraGeneratorDetermineCompilerMacrosAndIncludeDirs.cmake

## Purpose
This helper module gathers system include directories and builtin preprocessor macros for C and C++ so extra generators like Eclipse and CodeBlocks can model the compiler environment inside the IDE. It does that by invoking the real compiler and parsing verbose preprocessor output.

## Important APIs/data structures
The main macro is `_DETERMINE_GCC_SYSTEM_INCLUDE_DIRS(_lang resultIncludeDirs resultDefines)`. Persisted cache variables include `CMAKE_EXTRA_GENERATOR_C_SYSTEM_INCLUDE_DIRS`, `CMAKE_EXTRA_GENERATOR_C_SYSTEM_DEFINED_MACROS`, `CMAKE_EXTRA_GENERATOR_CXX_SYSTEM_INCLUDE_DIRS`, and `CMAKE_EXTRA_GENERATOR_CXX_SYSTEM_DEFINED_MACROS`.

## Control flow
The macro writes a dummy file, chooses either the C or C++ compiler plus relevant `-std=` and `-stdlib=` flags, runs the compiler with `-v -E -x <lang> -dD`, then parses stderr for the `"search starts here"` block and stdout for `#define` lines. At module scope it temporarily forces `LC_ALL`, `LC_MESSAGES`, and `LANG` to `C` so the verbose output is parseable, computes C and C++ include/macro caches for GNU/LCC/Intel/Clang families or uses `%INCLUDE%` for MSVC, and restores the original locale environment.

## Dependencies
The file depends on the configured C and C++ compiler commands, the `CMakeFiles` scratch directory under the binary tree, and predictable compiler verbose output in English. It is included by extra-generator helper modules rather than directly by projects.

## Integration points
`CMakeFindEclipseCDT4.cmake` and `CMakeFindCodeBlocks.cmake` include this module so their generators can emit project metadata with correct headers and predefined macros. Those caches improve IDE parsing, code completion, and source navigation for generated project files.

## Risks
The parsing logic is regex-driven and compiler-output-sensitive, so vendor or version changes can easily break include or macro extraction. Locale handling is also global for the configure process while this module runs, which is pragmatic but means any parallel assumptions about environment state would be unsafe.

## Test/build signals
Success populates the `CMAKE_EXTRA_GENERATOR_*` internal cache variables with include directories and macro name/value pairs. Typical failure symptoms are empty cache entries, IDE projects missing system headers, or parsing issues when compiler output no longer contains the expected English markers.
