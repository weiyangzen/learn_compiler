# Research: sources/cmake/Tests/QtAutogen/GlobalAutogenTarget/GAT/CMakeLists.txt

## Purpose
Configures the `GAT` test scope and declares build targets such as `all_autogen`, `all_autorcc`, `gat` to exercise generator or platform-specific behavior under CMake's test suite.

## Important APIs/Data Structures
- Build targets: `all_autogen` (custom_target), `all_autorcc` (custom_target), `gat` (executable)
- Variables set or overridden: `CMAKE_AUTOMOC`, `CMAKE_AUTOUIC`, `CMAKE_AUTORCC`, `CMAKE_AUTOGEN_ORIGIN_DEPENDS`, `CMAKE_GLOBAL_AUTOGEN_TARGET`, `CMAKE_GLOBAL_AUTORCC_TARGET`
- Key CMake properties/variables referenced: `CMAKE_CURRENT_SOURCE_DIR`, `AUTOMOC`, `CMAKE_AUTOMOC`, `CMAKE_AUTOUIC`, `CMAKE_AUTORCC`, `CMAKE_AUTOGEN_ORIGIN_DEPENDS`, `CMAKE_GLOBAL_AUTOGEN_TARGET`, `CMAKE_GLOBAL_AUTORCC_TARGET`

## Control Flow
- Execution is declarative and proceeds in file order through commands such as `cmake_minimum_required`, `project`, `include`, `include_directories`, `set`, `add_subdirectory`, `add_custom_target`, `add_executable`.
- Later commands register side effects with the generated buildsystem, so observable behavior often happens at build, install, or test time rather than during configure.

## Dependencies
- Direct script/module dependencies: `include("../../AutogenCoreTest.cmake")`, `add_subdirectory(sda)`, `add_subdirectory(sdb)`, `add_subdirectory(sdc)`
- Depends on source files in the same directory tree to make the declared targets linkable or compilable.

## Integration Points
- Feeds target metadata into the generator backend; downstream test harnesses usually validate emitted compiler, linker, install-name, or autogen behavior through these targets.
- Integrates with sibling directories or helper modules, so behavior can span multiple configure scopes and generated files.

## Risks
- Because the file is declarative, small property or variable changes can silently alter downstream generator behavior without obvious local compile errors.

## Test/Build Signals
- Build health is signaled by whether generated targets compile/link and by any custom commands or run targets attached to them.
