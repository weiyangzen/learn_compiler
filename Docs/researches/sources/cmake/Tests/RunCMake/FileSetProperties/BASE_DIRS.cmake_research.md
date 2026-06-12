# Research: sources/cmake/Tests/RunCMake/FileSetProperties/BASE_DIRS.cmake

## Purpose
Implements a focused CMake fixture or assertion script for the `FileSetProperties` tests.

## Important APIs/Data Structures
Key CMake entry points include `enable_language()`, `add_library()`, `target_sources()`, `get_property()`, `if()`, `message()`, `endif()`, `file()`, `set_property()`.

## Control Flow
The script configures targets/properties or runs assertions in a mostly linear sequence with occasional platform or policy branches.

## Dependencies
Dependencies are listed neighbor `sources/cmake/Tests/RunCMake/FileSetProperties/CMakeLists.txt`, listed neighbor `sources/cmake/Tests/RunCMake/FileSetProperties/RunCMakeTest.cmake`, language enablement `C`.

## Integration Points
## Integration points
directly orchestrated by `sources/cmake/Tests/RunCMake/FileSetProperties/RunCMakeTest.cmake`, declared or included from `sources/cmake/Tests/RunCMake/FileSetProperties/CMakeLists.txt`, included or executed as a named case within the subtree test harness.

## Risks
Primary risks are tests depend on exact failure timing and message text, so innocuous command changes can flip expectations.

## Test/Build Signals
## Test/build signals
exercises commands `add_library()`, `target_sources()`, `file()`; covered from harness `sources/cmake/Tests/RunCMake/FileSetProperties/RunCMakeTest.cmake`.
