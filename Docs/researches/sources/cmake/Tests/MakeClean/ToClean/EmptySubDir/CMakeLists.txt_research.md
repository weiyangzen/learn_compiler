# Research: sources/cmake/Tests/MakeClean/ToClean/EmptySubDir/CMakeLists.txt

## Purpose
Configures the `EmptySubDir` test scope to exercise generator or platform-specific behavior under CMake's test suite.

## Important APIs/Data Structures
- Variables set or overridden: `CSD`, `CBD`, `DirPropFileRel`, `DirPropFileAbs`
- Key CMake properties/variables referenced: `CMAKE_CURRENT_SOURCE_DIR`, `CMAKE_CURRENT_BINARY_DIR`

## Control Flow
- Execution is declarative and proceeds in file order through commands such as `cmake_minimum_required`, `set`, `writeCleanFile`, `set_directory_properties`, `addCleanFile`, `set_property`.

## Dependencies
- Depends primarily on built-in CMake commands and the generator/toolchain behavior exercised by the surrounding test.

## Integration Points
- Integrates at configure time by mutating directory or cache state that sibling test scripts consume later.

## Risks
- Because the file is declarative, small property or variable changes can silently alter downstream generator behavior without obvious local compile errors.

## Test/Build Signals
- Primary signal is whether CMake can configure the directory without policy, syntax, or dependency errors.
