# Research: sources/cmake/Tests/RunCMake/Ninja/JobPoolUsesTerminal-stderr.txt

## Purpose
This file is an expected `stderr` fixture for `JobPoolUsesTerminal`. It encodes the textual outcome that the RunCMake harness compares against actual configure/build output, so its main job is to pin behavior that would otherwise be easy to regress silently. The payload spans 9 lines.
Key payload excerpt: `^CMake Error at JobPoolUsesTerminal\.cmake:1 \(add_custom_command\): add_custom_command JO...`

## Important APIs/Data Structures
- Fixture payload: `^CMake Error at JobPoolUsesTerminal\.cmake:1 \(add_custom_command\): add_custom_command JOB_POOL is shadowed by USES_TER...`.
- The payload is comparison data rather than executable code; regex anchors, localized phrases, and exact diagnostic wording are the effective data structures here.

## Control Flow
This fixture does not drive control flow itself. The associated case script `sources/cmake/Tests/RunCMake/Ninja/JobPoolUsesTerminal.cmake` triggers configure/build work, and the RunCMake harness later loads this file as the expected textual outcome for comparison.

## Dependencies
- The fixture is consumed under the nearest harness `sources/cmake/Tests/RunCMake/Ninja/RunCMakeTest.cmake`.
- Primary associated case file: `sources/cmake/Tests/RunCMake/Ninja/JobPoolUsesTerminal.cmake`.

## Integration Points
- It plugs into `sources/cmake/Tests/RunCMake/Ninja/RunCMakeTest.cmake`, which is the nearest suite driver or project entry point.
- Related same-directory fixtures/cases: `sources/cmake/Tests/RunCMake/Ninja/JobPoolUsesTerminal.cmake`.

## Risks
- These fixtures are sensitive to wording drift, path formatting changes, locale/codepage differences, and tool-version updates. A legitimate upstream behavior change can require synchronized fixture updates.

## Test/Build Signals
- Nearest harness: `sources/cmake/Tests/RunCMake/Ninja/RunCMakeTest.cmake`.
- Comparison target: `sources/cmake/Tests/RunCMake/Ninja/JobPoolUsesTerminal.cmake`.
- Paired artifacts available in the same directory: `sources/cmake/Tests/RunCMake/Ninja/JobPoolUsesTerminal.cmake`.
- Payload summary: `^CMake Error at JobPoolUsesTerminal\.cmake:1 \(add_custom_command\): add_custom_command JOB_POOL is ...`.
