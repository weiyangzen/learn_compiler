# Research: sources/cmake/Tests/Complex/Executable/Included.cmake

## Purpose
implements a helper CMake script used by the surrounding test fixture to drive verification, setup, or scripted execution.

## Important APIs/Data Structures
- `get_directory_property()` is used directly in this file and drives the fixture behavior.

## Control Flow
- Execution is linear and script-mode oriented: variables are prepared, checks run, and errors stop the test early.

## Dependencies
- The file sits beside related fixture inputs such as `A.cxx`, `A.h`, `A.hh`, `A.txt`, `CMakeLists.txt`.

## Integration Points
- The file is one part of the larger Complex integration tree, so its real value comes from interactions with neighboring targets and generated files.

## Risks
- The fixture is sensitive to generator-, platform-, and toolchain-specific behavior, so small upstream changes can flip expectations even when the script is unchanged.

## Test/Build Signals
- Pass/fail is encoded through explicit `message(FATAL_ERROR ...)` assertions or nonzero external command results.

