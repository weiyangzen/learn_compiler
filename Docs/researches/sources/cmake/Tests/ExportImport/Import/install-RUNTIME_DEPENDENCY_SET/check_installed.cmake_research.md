# Research: sources/cmake/Tests/ExportImport/Import/install-RUNTIME_DEPENDENCY_SET/check_installed.cmake

## Purpose
Implements a CMake helper script for CMake-side test orchestration in the `install-RUNTIME_DEPENDENCY_SET` test case.

## Important APIs/Data Structures
- `include()`
- `if()`
- `elseif()`
- `set()`
- `endif()`

## Control Flow
Configuration proceeds through `include()`, `if()`, `check_installed()`, `elseif()`, `set()`, `endif()`with control decisions around `if()`.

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
