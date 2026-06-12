# Research: sources/cmake/Tests/FindPatch/Test/CMakeLists.txt

## Purpose
This file locates Patch and wires the result into the test build.

## Important APIs/Data Structures
- CMake commands: cmake_minimum_required, project, macro, if, message, endif, get_property, endmacro, find_package, _check.
- Imported targets or namespaces referenced: Patch::patch.
- Key CMake variables: Patch_EXECUTABLE, _imported_location, CMAKE_CURRENT_BINARY_DIR, CMAKE_COMMAND.

## Control Flow
- Starts by declaring the `TestFindPatch VERSION 1.0 LANGUAGES NONE` project context.
- Runs `find_package` for Patch before consumers are declared.

## Dependencies
- External package discovery depends on: Patch.
- Linked/imported targets include: Patch::patch.

## Integration Points
- Sits inside a leaf test directory and is invoked by a parent `ctest --build-and-test` wrapper or by the test driver directly.

## Risks
- Behavior is environment-sensitive because package discovery depends on installed SDKs, library layouts, and toolchain search paths.

## Test/Build Signals
- Configured under project declaration `TestFindPatch VERSION 1.0 LANGUAGES NONE`.
- Positive configuration requires `find_package` to resolve Patch.
