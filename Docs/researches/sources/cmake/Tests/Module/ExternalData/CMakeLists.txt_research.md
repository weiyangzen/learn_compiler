# Research: sources/cmake/Tests/Module/ExternalData/CMakeLists.txt

## Purpose
Configures the `ExternalDataTest` test scope to exercise generator or platform-specific behavior under CMake's test suite.

## Important APIs/Data Structures
- Variables set or overridden: `slash`, `ExternalData_URL_TEMPLATES`, `ExternalData_URL_ALGO_MD5_MyAlgoMap1`, `ExternalData_CUSTOM_SCRIPT_MyScript1`, `ExternalData_BINARY_ROOT`, `Data1CheckSpaces`
- Key CMake properties/variables referenced: `CMAKE_CURRENT_SOURCE_DIR`, `CMAKE_CURRENT_BINARY_DIR`, `CMAKE_COMMAND`

## Control Flow
- Execution is declarative and proceeds in file order through commands such as `cmake_minimum_required`, `project`, `include`, `if`, `set`, `endif`, `file`, `ExternalData_Add_Test`.
- Conditional blocks and loops gate language-specific setup, per-config properties, or optional subtests.

## Dependencies
- Direct script/module dependencies: `include(CTest)`, `include(ExternalData)`, `add_subdirectory(Data2)`, `add_subdirectory(Data3)`, `add_subdirectory(Data4)`, `add_subdirectory(Data5)`, `add_subdirectory(DataNoSymlinks)`, `add_subdirectory(DataStateRoot)`

## Integration Points
- Integrates with sibling directories or helper modules, so behavior can span multiple configure scopes and generated files.

## Risks
- Because the file is declarative, small property or variable changes can silently alter downstream generator behavior without obvious local compile errors.

## Test/Build Signals
- Primary signal is whether CMake can configure the directory without policy, syntax, or dependency errors.
