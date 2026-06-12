# Research: sources/cmake/Tests/Module/ExternalData/DataNoSymlinks/CMakeLists.txt

## Purpose
Configures the `DataNoSymlinks` test scope to exercise generator or platform-specific behavior under CMake's test suite.

## Important APIs/Data Structures
- Variables set or overridden: `ExternalData_NO_SYMLINKS`
- Key CMake properties/variables referenced: `CMAKE_COMMAND`, `CMAKE_CURRENT_SOURCE_DIR`

## Control Flow
- Execution is declarative and proceeds in file order through commands such as `set`, `ExternalData_Add_Test`, `ExternalData_Add_Target`.

## Dependencies
- Depends primarily on built-in CMake commands and the generator/toolchain behavior exercised by the surrounding test.

## Integration Points
- Integrates at configure time by mutating directory or cache state that sibling test scripts consume later.

## Risks
- Because the file is declarative, small property or variable changes can silently alter downstream generator behavior without obvious local compile errors.

## Test/Build Signals
- Primary signal is whether CMake can configure the directory without policy, syntax, or dependency errors.
