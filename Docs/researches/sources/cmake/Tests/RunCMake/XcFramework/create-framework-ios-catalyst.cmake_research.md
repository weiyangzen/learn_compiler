# Research: sources/cmake/Tests/RunCMake/XcFramework/create-framework-ios-catalyst.cmake

## Purpose
Platform wrapper for the XCFramework framework-creation matrix targeting iOS Catalyst. It also hard-codes `CMAKE_OSX_DEPLOYMENT_TARGET "15.0"` before inclusion.

## Important APIs/Data Structures
Primarily delegates to `create-framework.cmake`, optionally after setting a platform-specific deployment target.

## Control Flow
Set wrapper-specific variables if needed, then include the shared framework recipe.

## Dependencies
Depends on `create-framework.cmake` and the matching platform arguments supplied by `RunCMakeTest.cmake`.

## Integration Points
One leaf of the `create_libraries(framework)` matrix in the family driver.

## Risks
Wrapper correctness is mostly about preserving the right platform identifier and deployment target.

## Test/Build Signals
Success yields the iOS Catalyst framework slice used in the framework XCFramework bundle.
