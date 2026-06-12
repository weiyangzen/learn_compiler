# Research: sources/cmake/Modules/CMakeParseImplicitIncludeInfo.cmake

## Purpose
- Parses verbose compiler output to recover implicit system include directories. It is an internal helper used during compiler detection rather than a user-facing module.

## Important APIs/Data Structures
- `cmake_parse_implicit_include_line(line lang id_var log_var state_var)` handles single-line vendor-specific formats for Cray, PGI, SunPro, XL/XLClang, and Fujitsu.
- `cmake_parse_implicit_include_info(text lang dir_var log_var state_var)` scans multiline output using a simple state machine with `start`, `loading`, and `done`.
- Key transient data are `implicit_dirs_tmp`, the deduplicated `implicit_dirs`, and the textual `log` assembled for diagnostics.

## Control Flow
- The top-level parser first looks for GCC/Clang-style “search starts here” blocks. If absent, it delegates each line to the single-line parser for vendor-specific syntaxes.
- While in `loading`, it strips leading spaces, ignores framework-directory entries, normalizes slashes, and records each include path.
- After collection, it collapses absolute paths, rewrites deep relative paths relative to `CMAKE_BINARY_DIR`, skips shallow relative paths, removes duplicates, logs the result, and exports the final list through `PARENT_SCOPE`.

## Dependencies
- Depends on `CMAKE_<lang>_COMPILER_ID`, `CMAKE_BINARY_DIR`, and standard string/list/path commands.
- It is typically paired with compiler ABI/support detection logic elsewhere in CMake.

## Integration Points
- Compiler-detection modules can feed verbose compiler stderr/stdout into this parser to populate `CMAKE_<LANG>_IMPLICIT_INCLUDE_DIRECTORIES`.
- The returned log string is meant to be preserved in platform-info traces for debugging failed toolchain detection.

## Risks
- The parser is heuristic and vendor-specific, so new compiler output formats can silently degrade detection.
- Relative-path handling assumes CMake scratch-directory layout; if that assumption changes, path collapsing may become inaccurate.
- Framework directories are intentionally ignored here because they are expected to be handled separately.

## Test/Build Signals
- A successful parse sets the exported state to `done` and produces a non-empty implicit-directory list or an explicitly empty one for `nostdinc` cases.
- Failure is signaled through the log text rather than a hard error, allowing higher-level compiler detection to decide how to proceed.
