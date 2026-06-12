# Research: sources/cmake/Tests/RunCMake/XcFramework/create-executable-incomplete-link-phase.cmake

## Purpose
Negative consumer scenario that intentionally points at an incomplete XCFramework bundle missing some platform slices while also forcing known-location Xcode link phases.

## Important APIs/Data Structures
Delegates to the base executable scenario through `create-executable-link-phase.cmake`.

## Control Flow
Wrapper indirection only; the incomplete-bundle behavior is supplied by the harness variable `MYLIB_LIBRARY`, which points at `create-xcframework-incomplete-build/mylib.xcframework`.

## Dependencies
Depends on the incomplete XCFramework created earlier in `RunCMakeTest.cmake`.

## Integration Points
Paired with `-result.txt` and `-stderr.txt` fixtures that pin the expected failure mode.

## Risks
Negative fixture cases are brittle against diagnostic wording and platform-selection heuristics.

## Test/Build Signals
The expected signal is a configure/build failure explaining that the requested platform slice is missing from the incomplete XCFramework.
