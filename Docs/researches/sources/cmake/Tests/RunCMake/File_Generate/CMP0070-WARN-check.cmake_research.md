# Research: sources/cmake/Tests/RunCMake/File_Generate/CMP0070-WARN-check.cmake

## Purpose
Checks the post-run state for the `File_Generate` scenario, typically validating generated replies, installed artifacts, or captured diagnostics.

## Important APIs/Data Structures
Key CMake entry points include `foreach()`, `if()`, `file()`, `string()`, `endif()`, `else()`, `endforeach()`.

## Control Flow
The script runs after configure/build, reads generated artifacts or reply indexes, and raises `SEND_ERROR`/`FATAL_ERROR` if the observed state diverges from the case contract.

## Dependencies
Dependencies are listed neighbor `sources/cmake/Tests/RunCMake/File_Generate/CMakeLists.txt`, listed neighbor `sources/cmake/Tests/RunCMake/File_Generate/RunCMakeTest.cmake`.

## Integration Points
## Integration points
directly orchestrated by `sources/cmake/Tests/RunCMake/File_Generate/RunCMakeTest.cmake`, declared or included from `sources/cmake/Tests/RunCMake/File_Generate/CMakeLists.txt`, runs after configuration/build to validate produced state.

## Risks
Primary risks are fixture drift relative to the surrounding harness or generated outputs.

## Test/Build Signals
## Test/build signals
exercises commands `file()`; covered from harness `sources/cmake/Tests/RunCMake/File_Generate/RunCMakeTest.cmake`.
