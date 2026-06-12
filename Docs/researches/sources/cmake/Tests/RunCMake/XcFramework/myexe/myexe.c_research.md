# Research: sources/cmake/Tests/RunCMake/XcFramework/myexe/myexe.c

## Purpose
Tiny C source for the sample executable used in XCFramework consumption tests.

## Important APIs/Data Structures
Plain C `main`-style source with no significant local data model.

## Control Flow
Straight-line executable stub; the real test signal is whether it links against the selected XCFramework slice.

## Dependencies
Built by the various `create-executable*` scenarios.

## Integration Points
Provides the consumer executable half of the XCFramework linking matrix.

## Risks
Local logic is trivial; issues here usually trace back to target selection or Apple-platform linker configuration.

## Test/Build Signals
A successful link of `myexe` is one of the main end-to-end XCFramework consumption signals.
