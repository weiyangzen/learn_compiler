# Research: sources/cmake/Tests/RunCMake/File_Configure/SubDir-check.cmake

## Purpose
Checks the post-run state for the `File_Configure` scenario, typically validating generated replies, installed artifacts, or captured diagnostics.

## Important APIs/Data Structures
Key CMake entry points include `set()`, `if()`, `endif()`.

## Control Flow
The script runs after configure/build, reads generated artifacts or reply indexes, and raises `SEND_ERROR`/`FATAL_ERROR` if the observed state diverges from the case contract.

## Dependencies
Dependencies are listed neighbor `sources/cmake/Tests/RunCMake/File_Configure/CMakeLists.txt`, listed neighbor `sources/cmake/Tests/RunCMake/File_Configure/RunCMakeTest.cmake`.

## Integration Points
## Integration points
directly orchestrated by `sources/cmake/Tests/RunCMake/File_Configure/RunCMakeTest.cmake`, declared or included from `sources/cmake/Tests/RunCMake/File_Configure/CMakeLists.txt`, runs after configuration/build to validate produced state.

## Risks
Primary risks are fixture drift relative to the surrounding harness or generated outputs.

## Test/Build Signals
## Test/build signals
covered from harness `sources/cmake/Tests/RunCMake/File_Configure/RunCMakeTest.cmake`.
