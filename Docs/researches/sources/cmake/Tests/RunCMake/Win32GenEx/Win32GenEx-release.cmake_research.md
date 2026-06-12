# Research: sources/cmake/Tests/RunCMake/Win32GenEx/Win32GenEx-release.cmake

## Purpose
Thin scenario alias for the `Release` variant of the Win32 generator-expression test. It lets single-config generators reuse the shared `Win32GenEx.cmake` logic under a test-specific name.

## Important APIs/Data Structures
The file only includes `Win32GenEx.cmake`, so its effective API surface is the shared scenario module plus the externally supplied `CMAKE_BUILD_TYPE`.

## Control Flow
Configuration is a single include; all interesting behavior lives in the shared scenario file.

## Dependencies
Depends on `RunCMakeTest.cmake` to set the right build tree and `CMAKE_BUILD_TYPE` before invoking this alias.

## Integration Points
Exists because the top-level RunCMake driver names tests by source file stem.

## Risks
Very low local risk; its only role is to preserve the naming convention for the harness.

## Test/Build Signals
When invoked with a single-config generator, this file should lead to a successful Release build through the shared scenario.
