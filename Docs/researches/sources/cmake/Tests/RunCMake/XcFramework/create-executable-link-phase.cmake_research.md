# Research: sources/cmake/Tests/RunCMake/XcFramework/create-executable-link-phase.cmake

## Purpose
Variant of the executable consumer scenario that forces Xcode to use `KNOWN_LOCATION` link build phases for path-based XCFramework linking.

## Important APIs/Data Structures
Includes `create-executable.cmake` and then sets `XCODE_LINK_BUILD_PHASE_MODE` on `myexe` to `KNOWN_LOCATION`.

## Control Flow
Reuse the base executable/linking setup, then mutate the target property controlling Xcode link phase generation.

## Dependencies
Depends on `create-executable.cmake`, an existing `myexe` target, and Xcode generator support for the property.

## Integration Points
Included by the `*-link-phase-*` wrapper matrix exercised only for Xcode-based runs.

## Risks
Sensitive to generator-specific property handling; a regression may appear only in Xcode project generation, not command-line generators.

## Test/Build Signals
A passing build shows that known-location link phases still resolve the chosen XCFramework slice.
