# Research: sources/cmake/Tests/RunCMake/UseSWIG/CMP0086-OLD-build-check.cmake

## Purpose
This assertion script validates the `CMP0086-OLD-build-check.cmake` outcome by examining generated files, project metadata, or diagnostic state after the paired RunCMake scenario has executed.

## Important APIs/Data Structures
Primary CMake commands: if, set, endif. Notable variables/properties: NOT, EXISTS.

## Control Flow
Control flow is defensive and top-to-bottom: it computes artifact paths, checks for existence or regex/content matches, and sets `RunCMake_TEST_FAILED` before returning on the first mismatch.

## Dependencies
Companion files: CMP0086-OLD-stderr.txt, CMP0086-OLD.cmake Nearest harness: `sources/cmake/Tests/RunCMake/UseSWIG/RunCMakeTest.cmake`

## Integration Points
It plugs into the local RunCMake driver as a post-configure or post-build oracle and is coupled to the case family through sibling `*.cmake`, `*-stdout.txt`, `*-stderr.txt`, or `*-result.txt` artifacts.

## Risks
These checks are sensitive to generator naming, path layout, XML/project formatting, and exact emitted file content; minor upstream changes can fail the test even when the high-level feature still works.

## Test/Build Signals
Commands seen: if, set, endif Local companions: CMP0086-OLD-stderr.txt, CMP0086-OLD.cmake File snapshot: if (NOT EXISTS "${RunCMake_TEST_BINARY_DIR}/example.py") set (RunCMake_TEST_FAILED "Not found expected file: '${RunCMake_TEST_BINARY_DIR}/example.py'.") endif()
