# Research: sources/cmake/Tests/RunCMake/XcFramework/create-executable-target-link-phase.cmake

## Purpose
Xcode-specific imported-target variant that forces `myexe` to use `KNOWN_LOCATION` link build phases after the base imported-target scenario is configured.

## Important APIs/Data Structures
Includes `create-executable-target.cmake` and sets `XCODE_LINK_BUILD_PHASE_MODE` on `myexe`.

## Control Flow
Delegates to the base imported-target scenario and then tweaks the Xcode link phase mode.

## Dependencies
Depends on `create-executable-target.cmake` creating `myexe` and on Xcode property support.

## Integration Points
Used by the `create-executable-target-*-link-phase-*` wrappers in the Xcode-only branch of the master driver.

## Risks
Same generator-specific risks as the non-target link-phase variant, plus imported-target resolution.

## Test/Build Signals
Passing means imported-target XCFramework linkage remains correct under known-location link phases.
