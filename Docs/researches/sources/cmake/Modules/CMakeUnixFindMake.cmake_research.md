# Research: sources/cmake/Modules/CMakeUnixFindMake.cmake

## Purpose
- Discovers a make program on Unix-like systems and hides the result from normal cache editing.

## Important APIs/Data Structures
- Uses `find_program(CMAKE_MAKE_PROGRAM NAMES gmake make smake)` and `mark_as_advanced(CMAKE_MAKE_PROGRAM)`.

## Control Flow
- Straight-line detection only; the first matching program in the search path becomes `CMAKE_MAKE_PROGRAM`.

## Dependencies
- Depends on the host `PATH` and standard CMake program discovery behavior.

## Integration Points
- Supports generator setup that needs a conventional make executable.

## Risks
- Search-order preference means `gmake` wins over `make`, which is usually intentional but can surprise custom environments.

## Test/Build Signals
- The signal is the presence or absence of `CMAKE_MAKE_PROGRAM`.
