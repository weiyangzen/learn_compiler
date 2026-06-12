# Research: sources/cmake/Tests/FortranModules/Executable/CMakeLists.txt

## Purpose
This file defines build targets such as subdir_exe2.

## Important APIs/Data Structures
- CMake commands: include_directories, link_directories, add_executable, target_link_libraries, add_dependencies.
- Key CMake variables: Library_MODDIR, External_BINARY_DIR, CMAKE_CFG_INTDIR.

## Control Flow
- Creates targets in sequence: subdir_exe2.

## Dependencies
- Dependencies are primarily the surrounding CMake test harness and whatever toolchain/config package the script expects to be present.

## Integration Points
- Adjacent source files are built into `subdir_exe2` or sibling targets defined here.

## Risks
- The main risk is silent drift in CMake behavior if command ordering, variable names, or imported target conventions change upstream.

## Test/Build Signals
- Build targets declared: subdir_exe2.
