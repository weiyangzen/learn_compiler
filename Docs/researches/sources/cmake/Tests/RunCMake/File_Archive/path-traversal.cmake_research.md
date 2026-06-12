# Research: sources/cmake/Tests/RunCMake/File_Archive/path-traversal.cmake

## Purpose
Exercises `file(ARCHIVE_CREATE)` or `file(ARCHIVE_EXTRACT)` behavior for the `File_Archive` suite, focusing on format, encoding, compression, or safety semantics.

## Important APIs/Data Structures
Key CMake entry points include `set()`, `file()`, `execute_process()`, `if()`, `message()`, `endif()`.

## Control Flow
The script stages inputs, invokes external tools through `execute_process()`, then inspects generated files and emits CMake errors when postconditions are violated.

## Dependencies
Dependencies are listed neighbor `sources/cmake/Tests/RunCMake/File_Archive/CMakeLists.txt`, listed neighbor `sources/cmake/Tests/RunCMake/File_Archive/RunCMakeTest.cmake`, an available `Python_EXECUTABLE` for external helper execution.

## Integration Points
## Integration points
directly orchestrated by `sources/cmake/Tests/RunCMake/File_Archive/RunCMakeTest.cmake`, declared or included from `sources/cmake/Tests/RunCMake/File_Archive/CMakeLists.txt`, included or executed as a named case within the subtree test harness.

## Risks
Primary risks are conditional coverage gaps when Python is unavailable; tests depend on exact failure timing and message text, so innocuous command changes can flip expectations; security-sensitive archive extraction semantics must keep blocking traversal and absolute-path writes.

## Test/Build Signals
## Test/build signals
exercises commands `file()`, `execute_process()`; covered from harness `sources/cmake/Tests/RunCMake/File_Archive/RunCMakeTest.cmake`.
