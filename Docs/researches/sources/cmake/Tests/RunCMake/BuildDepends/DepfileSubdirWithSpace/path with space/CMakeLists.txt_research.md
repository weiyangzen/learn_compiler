# Research: sources/cmake/Tests/RunCMake/BuildDepends/DepfileSubdirWithSpace/path with space/CMakeLists.txt

## Purpose
This top-level CMake input defines the `path with space` test scenario, wiring targets, policies, or subdirectories needed for the surrounding RunCMake coverage.

## Important APIs/Data Structures
Primary commands: `add_custom_command()`, `add_custom_target()` Named artifacts: `/dummy.txt`, `  DEPFILE dummy.txt`

## Control Flow
The active steps are mostly side effects from `add_custom_command()`, `add_custom_target()`, so control flow is declarative and build-system oriented rather than algorithmic.

## Dependencies
Dependencies visible in the file include `/dummy.txt`, `DEPFILE dummy.txt`, the `cmake` executable invoked through `CMAKE_COMMAND`.

## Integration Points
This file integrates primarily through CMake evaluation order inside its directory, either as the main case script or as a helper included by a sibling case.

## Risks
Key risks are that dependency-scanner behavior is toolchain-dependent, so small compiler or linker changes can invalidate expectations; path quoting around spaces is easy to break across generators and shells.

## Test/Build Signals
Test/build signals come from `add_custom_command()`, `add_custom_target()`, which either configure the case or trigger the build step whose outputs are checked by sibling fixtures.
