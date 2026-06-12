# Research: sources/cmake/Tests/ExportImport/Import/check_installed.cmake

## Purpose
Implements a CMake helper script for status reporting in the `Import` test case.

## Important APIs/Data Structures
- `cmake_minimum_required()`
- `file()`
- `if()`
- `list()`
- `endif()`
- `message()`

## Control Flow
Configuration proceeds through `cmake_minimum_required()`, `function()`, `file()`, `if()`, `list()`, `endif()`with control decisions around `if()`.

## Dependencies
- No explicit dependencies are declared inside this file; most coupling is imposed by the surrounding test harness.

## Integration Points
- Referenced by `sources/cmake/Tests/ExportImport/Import/install-IMPORTED_RUNTIME_ARTIFACTS/CMakeLists.txt`
- Referenced by `sources/cmake/Tests/ExportImport/Import/install-IMPORTED_RUNTIME_ARTIFACTS/check_installed.cmake`
- Referenced by `sources/cmake/Tests/ExportImport/Import/install-RUNTIME_DEPENDENCIES/CMakeLists.txt`
- Referenced by `sources/cmake/Tests/ExportImport/Import/install-RUNTIME_DEPENDENCIES/check_installed.cmake`

## Risks
- Primary risk is semantic drift between what the script declares and what the regression test expects CMake to generate.

## Test/Build Signals
- Build feedback is mostly structural: the file exists so the surrounding test can assert that generation, discovery, or dependency scanning behaves as expected.
