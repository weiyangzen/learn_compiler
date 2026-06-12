# Research: sources/cmake/Tests/RunCMake/install/TARGETS-InstallFromSubDir/CMakeLists.txt

## Purpose
This file defines a concrete CMake project fixture used by the `install` RunCMake coverage. It supplies the minimum project structure needed for the surrounding case scripts to exercise behavior under realistic configure/build conditions. RunCMake install-command coverage for target installation rules, component selection, RPATH handling, optional artifacts, and helper install scripts/fixtures.

## Important APIs/Data Structures
Primary commands: `add_executable()`.

## Control Flow
The top-level flow is mostly declarative and proceeds in command order: `add_executable()`.

## Dependencies
Directly referenced dependencies from the file content are `main.c`. At the suite level it depends on the `install` RunCMake fixture conventions captured by the listed companion files.

## Integration Points
Textual references from other listed files include `CMP0180-NEW.cmake`, `CMP0180-OLD.cmake`, `CMP0180.cmake`.

## Risks
Key risks: the main risk is silent coupling to suite naming conventions and harness assumptions rather than internal logic complexity.

## Test/Build Signals
## Test/build signals
the filename itself signals comparison against actual command output.
