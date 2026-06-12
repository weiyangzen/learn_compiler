# Research: sources/cmake/Tests/CMakeLib/DebuggerSample/script.cmake

## Purpose
Acts as the script-mode fixture for debugger named-pipe testing.

## Important APIs/Data Structures
- Single command: `message(STATUS "This is an example script")`.

## Control Flow
- Executes one status message when run with `cmake -P`.

## Dependencies
- Depends only on the CMake script interpreter.

## Integration Points
- Referenced by `testDebuggerNamedPipe` in script mode to confirm the debugger pipe path works outside project configuration.

## Risks
- Minimal content means it validates transport/setup more than script semantics; richer script regressions would need separate fixtures.

## Test/Build Signals
- Pure fixture file, not directly registered as a test target.
