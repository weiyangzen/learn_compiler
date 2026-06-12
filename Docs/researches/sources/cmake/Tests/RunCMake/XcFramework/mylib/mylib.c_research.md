# Research: sources/cmake/Tests/RunCMake/XcFramework/mylib/mylib.c

## Purpose
Implementation source for the sample static library packaged into frameworks and XCFrameworks throughout this test family.

## Important APIs/Data Structures
Provides the concrete implementation for the public API declared in `mylib.h`; local logic is intentionally tiny because the test focus is packaging and linkage, not behavior.

## Control Flow
Straight-line C function implementation with negligible control-flow complexity.

## Dependencies
Built by `create-library-common.cmake` and `export-common.cmake`, then consumed by all later packaging/import scenarios.

## Integration Points
This file is the payload behind every `libmylib.a`, `mylib.framework`, and `mylib.xcframework` artifact created by the family.

## Risks
Any compile failure here stops the entire XCFramework matrix, but semantic regressions are unlikely because the source is intentionally minimal.

## Test/Build Signals
Compiling and archiving this file successfully is a prerequisite for every downstream XCFramework test in the family.
