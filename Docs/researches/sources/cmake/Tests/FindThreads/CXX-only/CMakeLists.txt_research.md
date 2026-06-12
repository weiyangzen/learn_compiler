# Research: sources/cmake/Tests/FindThreads/CXX-only/CMakeLists.txt

## Purpose
This file locates Threads and wires the result into the test build; defines build targets such as thr.

## Important APIs/Data Structures
- CMake commands: cmake_minimum_required, project, find_package, configure_file, if, add_executable, target_link_libraries, endif.
- Imported targets or namespaces referenced: Threads::Threads.
- Key CMake variables: CMAKE_CURRENT_SOURCE_DIR, CMAKE_CURRENT_BINARY_DIR.
- Source/config inputs mentioned directly: CheckForPthreads.cxx.

## Control Flow
- Starts by declaring the `FindThreads_CXX-only CXX` project context.
- Runs `find_package` for Threads before consumers are declared.
- Creates targets in sequence: thr.

## Dependencies
- External package discovery depends on: Threads.
- Linked/imported targets include: Threads::Threads.
- Local file dependencies referenced from this script: CheckForPthreads.cxx.

## Integration Points
- Adjacent source files are built into `thr` or sibling targets defined here.

## Risks
- Behavior is environment-sensitive because package discovery depends on installed SDKs, library layouts, and toolchain search paths.

## Test/Build Signals
- Configured under project declaration `FindThreads_CXX-only CXX`.
- Build targets declared: thr.
- Positive configuration requires `find_package` to resolve Threads.
