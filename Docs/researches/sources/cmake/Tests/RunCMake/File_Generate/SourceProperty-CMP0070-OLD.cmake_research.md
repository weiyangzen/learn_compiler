# Research: sources/cmake/Tests/RunCMake/File_Generate/SourceProperty-CMP0070-OLD.cmake

## Purpose
Exercises `file(GENERATE)` behavior for the `File_Generate` suite, including policy interactions, permissions, and regeneration semantics.

## Important APIs/Data Structures
Key CMake entry points include `enable_language()`, `add_library()`, `cmake_policy()`, `file()`, `target_sources()`.

## Control Flow
The script configures targets/properties or runs assertions in a mostly linear sequence with occasional platform or policy branches.

## Dependencies
Dependencies are listed neighbor `sources/cmake/Tests/RunCMake/File_Generate/CMakeLists.txt`, listed neighbor `sources/cmake/Tests/RunCMake/File_Generate/RunCMakeTest.cmake`, language enablement `C`.

## Integration Points
## Integration points
directly orchestrated by `sources/cmake/Tests/RunCMake/File_Generate/RunCMakeTest.cmake`, declared or included from `sources/cmake/Tests/RunCMake/File_Generate/CMakeLists.txt`, included or executed as a named case within the subtree test harness.

## Risks
Primary risks are fixture drift relative to the surrounding harness or generated outputs.

## Test/Build Signals
## Test/build signals
exercises commands `add_library()`, `file()`, `target_sources()`; covered from harness `sources/cmake/Tests/RunCMake/File_Generate/RunCMakeTest.cmake`.
