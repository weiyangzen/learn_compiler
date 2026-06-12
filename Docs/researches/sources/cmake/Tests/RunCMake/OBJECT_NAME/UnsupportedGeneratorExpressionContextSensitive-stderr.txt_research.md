# Research: sources/cmake/Tests/RunCMake/OBJECT_NAME/UnsupportedGeneratorExpressionContextSensitive-stderr.txt

## Purpose
This file is an expected `stderr` fixture for `UnsupportedGeneratorExpressionContextSensitive`. It encodes the textual outcome that the RunCMake harness compares against actual configure/build output, so its main job is to pin behavior that would otherwise be easy to regress silently. The payload spans 10 lines.
Key payload excerpt: `CMake Error in CMakeLists\.txt: The "OBJECT_NAME" property for .*/Tests/RunCMake/OBJECT_NA...`

## Important APIs/Data Structures
- Fixture payload: `CMake Error in CMakeLists\.txt: The "OBJECT_NAME" property for .*/Tests/RunCMake/OBJECT_NAME/lib\.c contains a context-s...`.
- The payload is comparison data rather than executable code; regex anchors, localized phrases, and exact diagnostic wording are the effective data structures here.

## Control Flow
This fixture does not drive control flow itself. The associated case script `sources/cmake/Tests/RunCMake/OBJECT_NAME/UnsupportedGeneratorExpressionContextSensitive.cmake` triggers configure/build work, and the RunCMake harness later loads this file as the expected textual outcome for comparison.

## Dependencies
- The fixture is consumed under the nearest harness `sources/cmake/Tests/RunCMake/OBJECT_NAME/RunCMakeTest.cmake`.
- Primary associated case file: `sources/cmake/Tests/RunCMake/OBJECT_NAME/UnsupportedGeneratorExpressionContextSensitive.cmake`.

## Integration Points
- It plugs into `sources/cmake/Tests/RunCMake/OBJECT_NAME/RunCMakeTest.cmake`, which is the nearest suite driver or project entry point.
- Related same-directory fixtures/cases: `sources/cmake/Tests/RunCMake/OBJECT_NAME/UnsupportedGeneratorExpressionContextSensitive.cmake`.

## Risks
- These fixtures are sensitive to wording drift, path formatting changes, locale/codepage differences, and tool-version updates. A legitimate upstream behavior change can require synchronized fixture updates.

## Test/Build Signals
- Nearest harness: `sources/cmake/Tests/RunCMake/OBJECT_NAME/RunCMakeTest.cmake`.
- Comparison target: `sources/cmake/Tests/RunCMake/OBJECT_NAME/UnsupportedGeneratorExpressionContextSensitive.cmake`.
- Paired artifacts available in the same directory: `sources/cmake/Tests/RunCMake/OBJECT_NAME/UnsupportedGeneratorExpressionContextSensitive.cmake`.
- Payload summary: `CMake Error in CMakeLists\.txt: The "OBJECT_NAME" property for .*/Tests/RunCMake/OBJECT_NAME/lib\.c ...`.
