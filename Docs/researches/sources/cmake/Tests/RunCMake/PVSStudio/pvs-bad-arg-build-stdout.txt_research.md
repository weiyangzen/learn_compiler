# Research: sources/cmake/Tests/RunCMake/PVSStudio/pvs-bad-arg-build-stdout.txt

## Purpose
This file is an expected `stdout` fixture for `pvs-bad-arg`. It encodes the textual outcome that the RunCMake harness compares against actual configure/build output, so its main job is to pin behavior that would otherwise be easy to regress silently. The payload spans 1 line.
Key payload excerpt: `stderr from bad command line arg '-bad'`

## Important APIs/Data Structures
- Fixture payload: `stderr from bad command line arg '-bad'`.
- The payload is comparison data rather than executable code; regex anchors, localized phrases, and exact diagnostic wording are the effective data structures here.

## Control Flow
This fixture does not drive control flow itself. The associated case script `sources/cmake/Tests/RunCMake/PVSStudio/pvs-bad-arg.cmake` triggers configure/build work, and the RunCMake harness later loads this file as the expected textual outcome for comparison.

## Dependencies
- The fixture is consumed under the nearest harness `sources/cmake/Tests/RunCMake/PVSStudio/RunCMakeTest.cmake`.
- Primary associated case file: `sources/cmake/Tests/RunCMake/PVSStudio/pvs-bad-arg.cmake`.

## Integration Points
- It plugs into `sources/cmake/Tests/RunCMake/PVSStudio/RunCMakeTest.cmake`, which is the nearest suite driver or project entry point.
- Related same-directory fixtures/cases: `sources/cmake/Tests/RunCMake/PVSStudio/pvs-bad-arg.cmake`, `sources/cmake/Tests/RunCMake/PVSStudio/pvs.cmake`.

## Risks
- These fixtures are sensitive to wording drift, path formatting changes, locale/codepage differences, and tool-version updates. A legitimate upstream behavior change can require synchronized fixture updates.

## Test/Build Signals
- Nearest harness: `sources/cmake/Tests/RunCMake/PVSStudio/RunCMakeTest.cmake`.
- Comparison target: `sources/cmake/Tests/RunCMake/PVSStudio/pvs-bad-arg.cmake`.
- Paired artifacts available in the same directory: `sources/cmake/Tests/RunCMake/PVSStudio/pvs-bad-arg.cmake`, `sources/cmake/Tests/RunCMake/PVSStudio/pvs.cmake`.
- Payload summary: `stderr from bad command line arg '-bad'`.
