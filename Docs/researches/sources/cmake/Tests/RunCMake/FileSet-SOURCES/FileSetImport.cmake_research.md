# Research: sources/cmake/Tests/RunCMake/FileSet-SOURCES/FileSetImport.cmake

## Purpose
Implements a focused CMake fixture or assertion script for the `FileSet-SOURCES` tests.

## Important APIs/Data Structures
Key CMake entry points include `enable_language()`, `get_property()`, `function()`, `unset()`, `if()`, `message()`, `endif()`, `endfunction()`, `cmake_path()`, `set()`.

## Control Flow
The script configures targets/properties or runs assertions in a mostly linear sequence with occasional platform or policy branches.

## Dependencies
Dependencies are listed neighbor `sources/cmake/Tests/RunCMake/FileSet-SOURCES/CMakeLists.txt`, listed neighbor `sources/cmake/Tests/RunCMake/FileSet-SOURCES/RunCMakeTest.cmake`, language enablement `C`.

## Integration Points
## Integration points
directly orchestrated by `sources/cmake/Tests/RunCMake/FileSet-SOURCES/RunCMakeTest.cmake`, declared or included from `sources/cmake/Tests/RunCMake/FileSet-SOURCES/CMakeLists.txt`, included or executed as a named case within the subtree test harness.

## Risks
Primary risks are tests depend on exact failure timing and message text, so innocuous command changes can flip expectations.

## Test/Build Signals
## Test/build signals
covered from harness `sources/cmake/Tests/RunCMake/FileSet-SOURCES/RunCMakeTest.cmake`.
