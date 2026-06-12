# Research: sources/cmake/Tests/RunCMake/File_Archive/CMP0213-OLD-fails.cmake

## Purpose
Implements a focused CMake fixture or assertion script for the `File_Archive` tests.

## Important APIs/Data Structures
Key CMake entry points include `set()`, `cmake_policy()`, `include()`, `check_magic()`.

## Control Flow
The script configures targets/properties or runs assertions in a mostly linear sequence with occasional platform or policy branches.

## Dependencies
Dependencies are listed neighbor `sources/cmake/Tests/RunCMake/File_Archive/CMakeLists.txt`, listed neighbor `sources/cmake/Tests/RunCMake/File_Archive/RunCMakeTest.cmake`, `include(${CMAKE_CURRENT_LIST_DIR}/utf-8-paths.cmake)`, `include(${CMAKE_CURRENT_LIST_DIR}/roundtrip.cmake)`.

## Integration Points
## Integration points
directly orchestrated by `sources/cmake/Tests/RunCMake/File_Archive/RunCMakeTest.cmake`, declared or included from `sources/cmake/Tests/RunCMake/File_Archive/CMakeLists.txt`, included or executed as a named case within the subtree test harness.

## Risks
Primary risks are fixture drift relative to the surrounding harness or generated outputs.

## Test/Build Signals
## Test/build signals
covered from harness `sources/cmake/Tests/RunCMake/File_Archive/RunCMakeTest.cmake`.
