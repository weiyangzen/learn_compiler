# Research: sources/cmake/Tests/RunCMake/XcFramework/create-executable-target-framework-link-phase-ios-catalyst.cmake

## Purpose
Platform wrapper for the imported-target framework XCFramework consumer with Xcode link-phase override scenario targeting iOS Catalyst. It also sets `CMAKE_OSX_DEPLOYMENT_TARGET "15.0"` before inclusion.

## Important APIs/Data Structures
Primarily delegates to `create-executable-target-link-phase.cmake` after any tiny wrapper-specific variable setup.

## Control Flow
Most of the control flow is deferred to the shared base scenario; this wrapper mainly binds a platform name into the master matrix.

## Dependencies
Depends on the selected base scenario, the sample consumer sources, and the harness-provided `MYLIB_LIBRARY` path for this platform slice.

## Integration Points
This is one leaf in the XCFramework consumer matrix assembled by `RunCMakeTest.cmake`.

## Risks
These wrapper files are intentionally tiny, so their main risk is stale platform naming or deployment-target assumptions rather than local logic errors.

## Test/Build Signals
A successful run proves that the iOS Catalyst slice can be consumed through the selected linking mode for this matrix entry.
