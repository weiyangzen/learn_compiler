# Research: sources/cmake/Tests/RunCMake/return/subdir/CMakeLists.txt

## Purpose
This file defines a concrete CMake project fixture used by the `return` RunCMake coverage. It supplies the minimum project structure needed for the surrounding case scripts to exercise behavior under realistic configure/build conditions. RunCMake coverage for the `return()` command, propagation semantics, and policy `CMP0140`.

## Important APIs/Data Structures
Primary commands: `set()`, `unset()`, `return()`.

## Control Flow
The top-level flow is mostly declarative and proceeds in command order: `set()` -> `unset()` -> `return()`.

## Dependencies
Directly referenced dependencies from the file content are minimal or absent. At the suite level it depends on the `return` RunCMake fixture conventions captured by the listed companion files.

## Integration Points
Textual references from other listed files include `CMP0180-NEW.cmake`, `CMP0180-OLD.cmake`, `CMP0180.cmake`.

## Risks
Key risks: the main risk is silent coupling to suite naming conventions and harness assumptions rather than internal logic complexity.

## Test/Build Signals
## Test/build signals
the filename itself signals comparison against actual command output.
