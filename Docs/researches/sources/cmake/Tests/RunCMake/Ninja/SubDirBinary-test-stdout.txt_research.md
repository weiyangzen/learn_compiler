# Research: sources/cmake/Tests/RunCMake/Ninja/SubDirBinary-test-stdout.txt

## Purpose
This file is an expected `stdout` fixture for `SubDirBinary-test-stdout`. It encodes the textual outcome that the RunCMake harness compares against actual configure/build output, so its main job is to pin behavior that would otherwise be easy to regress silently. The payload spans 1 line.
Key payload excerpt: `1/1 Test #1: SubDirSourceTest`

## Important APIs/Data Structures
- Fixture payload: `1/1 Test #1: SubDirSourceTest`.
- The payload is comparison data rather than executable code; regex anchors, localized phrases, and exact diagnostic wording are the effective data structures here.

## Control Flow
This fixture participates only at comparison time: another CMake script or harness action produces actual output, and this file provides the expected text against which that output is checked.

## Dependencies
- The fixture is consumed under the nearest harness `sources/cmake/Tests/RunCMake/Ninja/RunCMakeTest.cmake`.

## Integration Points
- It plugs into `sources/cmake/Tests/RunCMake/Ninja/RunCMakeTest.cmake`, which is the nearest suite driver or project entry point.

## Risks
- These fixtures are sensitive to wording drift, path formatting changes, locale/codepage differences, and tool-version updates. A legitimate upstream behavior change can require synchronized fixture updates.

## Test/Build Signals
- Nearest harness: `sources/cmake/Tests/RunCMake/Ninja/RunCMakeTest.cmake`.
- Payload summary: `1/1 Test #1: SubDirSourceTest`.
