# Research: sources/cmake/Tests/RunCMake/File_Archive/extract-through-symlink.cmake

## Purpose
Exercises `file(ARCHIVE_CREATE)` or `file(ARCHIVE_EXTRACT)` behavior for the `File_Archive` suite, focusing on format, encoding, compression, or safety semantics.

## Important APIs/Data Structures
Key CMake entry points include `set()`, `include()`.

## Control Flow
The script configures targets/properties or runs assertions in a mostly linear sequence with occasional platform or policy branches.

## Dependencies
Dependencies are listed neighbor `sources/cmake/Tests/RunCMake/File_Archive/CMakeLists.txt`, listed neighbor `sources/cmake/Tests/RunCMake/File_Archive/RunCMakeTest.cmake`, `include(${CMAKE_CURRENT_LIST_DIR}/roundtrip.cmake)`.

## Integration Points
## Integration points
directly orchestrated by `sources/cmake/Tests/RunCMake/File_Archive/RunCMakeTest.cmake`, declared or included from `sources/cmake/Tests/RunCMake/File_Archive/CMakeLists.txt`, included or executed as a named case within the subtree test harness.

## Risks
Primary risks are security-sensitive archive extraction semantics must keep blocking traversal and absolute-path writes.

## Test/Build Signals
## Test/build signals
covered from harness `sources/cmake/Tests/RunCMake/File_Archive/RunCMakeTest.cmake`.
