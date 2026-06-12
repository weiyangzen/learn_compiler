# Research: sources/cmake/Tests/RunCMake/CMP0116/Subdirectory/CMakeLists.txt

## Purpose
This top-level CMake input defines the `Subdirectory` test scenario, wiring targets, policies, or subdirectories needed for the surrounding RunCMake coverage.

## Important APIs/Data Structures
Primary commands: `add_custom_command()`, `add_custom_target()` Named artifacts: `  OUTPUT sub.txt`, `sub.txt`, `subdep.txt`, `substamp.txt`, `/WriteDepfile.cmake`, `sub ALL DEPENDS sub.txt`

## Control Flow
The active steps are mostly side effects from `add_custom_command()`, `add_custom_target()`, so control flow is declarative and build-system oriented rather than algorithmic.

## Dependencies
Dependencies visible in the file include `OUTPUT sub.txt`, `sub.txt`, `subdep.txt`, `substamp.txt`, `/WriteDepfile.cmake`, `sub ALL DEPENDS sub.txt`, the `cmake` executable invoked through `CMAKE_COMMAND`.

## Integration Points
This file integrates primarily through CMake evaluation order inside its directory, either as the main case script or as a helper included by a sibling case.

## Risks
Key risks are that dependency-scanner behavior is toolchain-dependent, so small compiler or linker changes can invalidate expectations.

## Test/Build Signals
Test/build signals come from `add_custom_command()`, `add_custom_target()`, which either configure the case or trigger the build step whose outputs are checked by sibling fixtures.
