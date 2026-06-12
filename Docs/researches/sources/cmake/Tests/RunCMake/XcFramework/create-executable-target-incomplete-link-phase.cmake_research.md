# Research: sources/cmake/Tests/RunCMake/XcFramework/create-executable-target-incomplete-link-phase.cmake

## Purpose
Negative imported-target consumer scenario that reuses an intentionally incomplete XCFramework bundle while forcing Xcode known-location link phases.

## Important APIs/Data Structures
Delegates to the imported-target base scenario through `create-executable-target-link-phase.cmake`.

## Control Flow
Wrapper-only control flow; the failure comes from `MYLIB_LIBRARY` pointing at an incomplete XCFramework lacking the active platform slice.

## Dependencies
Depends on the incomplete XCFramework created by the family driver.

## Integration Points
Validated by sibling `-result.txt` and `-stderr.txt` fixtures.

## Risks
Same brittleness as other negative diagnostic fixtures, with the added imported-target code path.

## Test/Build Signals
Expected outcome is failure with a message about the missing slice or unusable XCFramework input.
