# Research: sources/cmake/Tests/RunCMake/FetchContent/IncludesSystem/CMakeLists.txt

## Purpose
This `CMakeLists.txt` is a miniature project fixture for the `FetchContent` test suite. Its role is to provide a realistic configure/build target that a higher-level RunCMake script can add, fetch, query, or introspect.

## Important APIs/Data Structures
The main APIs are the CMake project commands found here: `project`, `FetchContent_Declare`, `FetchContent_MakeAvailable`, `add_library`, `set_target_properties`, `add_executable`. The data structures are target properties, include directories, install rules, cache entries, or global properties established by the project during configuration.

## Control Flow
Configuration starts at this file, evaluates its project declaration and target setup, and then leaves observable state for the outer test harness. The visible content is: project(SystemSub NONE) FetchContent_Declare( SubSub1 SOURCE_DIR ${CMAKE_CURRENT_LIST_DIR}/SubSub1 SYSTEM ) FetchContent_Declare( SubSub2 SOURCE_DIR ${CMAKE_CURRENT_LIST_DIR}/SubSub2 ) FetchContent_MakeAvailable(SubSub1 SubSub2) add_libr...

## Dependencies
Within the listed subset, this project depends on files such as none within the listed subset when they live under the same fixture tree. It also relies on the outer `.cmake` driver that chooses when to configure or build the project.

## Integration Points
Its integration surface is primarily the parent test directory `sources/cmake/Tests/RunCMake/FetchContent/IncludesSystem` and the driver scripts that reference this source tree. For FetchContent and FileAPI cases, the file is usually consumed by `FetchContent_MakeAvailable()`, `add_subdirectory()`, or by a generated build tree queried through the file API.

## Risks
Fixture projects are sensitive to generator behavior, include path semantics, installation metadata, and policy-dependent defaults. Because the projects are intentionally small, a single command change can alter the whole observed behavior.

## Test/Build Signals
The key signal is whether CMake can configure the fixture and expose the exact state the outer test expects. In build-oriented cases, compiler success or an intentionally triggered compile failure is also part of the signal.
