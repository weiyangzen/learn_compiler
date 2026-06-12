# Research: sources/cmake/Tests/RunCMake/XcFramework/import-macos-install-specific-no-xcframework.cmake

## Purpose
Thin wrapper that includes `import-common.cmake` against a package layout without the XCFramework bundle present.

## Important APIs/Data Structures
Its local API surface is the single `include(import-common.cmake)` call; the important context comes from the outer harness supplying `mylib_DIR` and platform toolchain arguments.

## Control Flow
Single-include dispatch into the relevant shared import scenario.

## Dependencies
Depends on exported package metadata already produced by the XCFramework export test steps.

## Integration Points
One leaf of the import matrix driven from `RunCMakeTest.cmake` and paired with stdout fixtures when path output is asserted.

## Risks
Almost all risk is in the surrounding package layout; the wrapper itself mainly preserves the matrix naming contract.

## Test/Build Signals
A passing run should either print the resolved imported target path or, in the no-XCFramework case, prove fallback behavior remains valid.
