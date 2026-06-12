# Research: sources/cmake/Tests/FortranModules/ModulesViaSubdirTargetObjectsLink/CMakeLists.txt

## Purpose
This file defines build targets such as mvstol_lib, mvstol_use.

## Important APIs/Data Structures
- CMake commands: add_subdirectory, add_library, target_link_libraries, target_include_directories.
- Key CMake variables: CMAKE_CURRENT_BINARY_DIR.

## Control Flow
- Creates targets in sequence: mvstol_lib, mvstol_use.

## Dependencies
- Dependencies are primarily the surrounding CMake test harness and whatever toolchain/config package the script expects to be present.

## Integration Points
- Adjacent source files are built into `mvstol_lib` or sibling targets defined here.

## Risks
- The main risk is silent drift in CMake behavior if command ordering, variable names, or imported target conventions change upstream.

## Test/Build Signals
- Build targets declared: mvstol_lib, mvstol_use.
