# Research: sources/cmake/Tests/ExternalProjectUpdate/ExternalProjectUpdateTest.cmake

## Purpose
Implements a CMake helper script for package discovery, status reporting in the `ExternalProjectUpdate` test case.

## Important APIs/Data Structures
- `message()`
- `set()`
- `file()`
- `if()`
- `endif()`
- `find_package()`
- `foreach()`
- `string()`

## Control Flow
Configuration proceeds through `macro()`, `message()`, `set()`, `file()`, `execute_process()`, `if()`with control decisions around `if()`, `find_package()`, `foreach()`.

## Dependencies
- package `Git`

## Integration Points
- Touches sibling `sources/cmake/Tests/ExternalProjectUpdate/CMakeLists.txt`

## Risks
- External package discovery makes the scenario environment-sensitive and prone to false negatives when dependencies are absent or version-skewed.

## Test/Build Signals
- Depends on package-resolution success, which makes configuration logs an important debugging signal.
