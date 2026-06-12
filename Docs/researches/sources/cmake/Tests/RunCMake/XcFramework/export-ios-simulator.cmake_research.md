# Research: sources/cmake/Tests/RunCMake/XcFramework/export-ios-simulator.cmake

## Purpose
Platform wrapper that binds `iOS Simulator` context into the shared XCFramework export scenario.

## Important APIs/Data Structures
Typically sets `platform_name` / `platform_arg`-related context or deployment-specific defaults implicitly through the outer harness, then includes `export-common.cmake`.

## Control Flow
Wrapper-only indirection into the common export recipe.

## Dependencies
Depends on `export-common.cmake` and the per-platform toolchain arguments selected by `RunCMakeTest.cmake`.

## Integration Points
Each wrapper contributes one platform slice to the exported package-config matrix.

## Risks
Low local complexity; errors tend to be platform-selection mismatches rather than control-flow bugs.

## Test/Build Signals
Success yields exported package metadata for the iOS Simulator slice.
