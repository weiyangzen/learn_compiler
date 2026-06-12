# Research: sources/cmake/Utilities/ClangTidyModule/Tests/RunClangTidy.cmake

## Purpose
- This CMake script performs a focused verification or helper role for the test scenario around `sources/cmake/Utilities/ClangTidyModule/Tests/RunClangTidy.cmake`.

## Important APIs/Data Structures
- Key CMake commands used here include: `set()`, `if()`, `endif()`, `file()`, `string()`, `else()`, `configure_file()`, `foreach()`, `endforeach()`, `execute_process()`.
- Important variables referenced in the script include: `CMAKE_CURRENT_LIST_DIR`, `CHECK_NAME`, `CMAKE_CURRENT_LIST_DIR`, `CHECK_NAME`, `CMAKE_CURRENT_LIST_DIR`, `CHECK_NAME`, `CMAKE_CURRENT_LIST_DIR`, `CHECK_NAME`, `expect_stdout`, `RunClangTidy_BINARY_DIR`.

## Control Flow
- The script reads or inspects generated artifacts, derives intermediate lists, and fails fast with `message(FATAL_ERROR ...)` when expectations are not met.
- Branching is data-driven through CMake conditionals and list iteration rather than runtime code paths.

## Dependencies
- Sibling inputs in the same directory indicate its local build context: `CMakeLists.txt`, `cmake-ostringstream-use-cmstrcat-stdout.txt`, `cmake-ostringstream-use-cmstrcat.cxx`, `cmake-string-concatenation-use-cmstrcat-fixit.cxx`, `cmake-string-concatenation-use-cmstrcat-stdout.txt`, `cmake-string-concatenation-use-cmstrcat.cxx`, `cmake-use-bespoke-enum-class-stdout.txt`, `cmake-use-bespoke-enum-class.cxx`.

## Integration Points
- The script integrates into the test harness by turning missing files, property mismatches, or package-content regressions into configure/test failures.

## Risks
- Generator-specific properties and string-matched expectations can become brittle when upstream project file formats or toolchain defaults change.
- Artifact discovery through globbing can produce false positives or ambiguous matches if multiple outputs are left in the package directory.
- Direct flag rewriting is sensitive to compiler default changes and may silently miss equivalent flags in newer toolsets.

## Test/Build Signals
- Negative test signaling is explicit: expectation failures terminate CMake with `FATAL_ERROR`.
