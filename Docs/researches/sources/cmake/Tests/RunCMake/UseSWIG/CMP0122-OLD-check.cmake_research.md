# Research: sources/cmake/Tests/RunCMake/UseSWIG/CMP0122-OLD-check.cmake

## Purpose
This assertion script validates the `CMP0122-OLD-check.cmake` outcome by examining generated files, project metadata, or diagnostic state after the paired RunCMake scenario has executed.

## Important APIs/Data Structures
Primary CMake commands: cmake_policy, file, list, if, string, endif. Notable variables/properties: VERSION, STRINGS, CMP0122, GET, APPEND.

## Control Flow
Control flow is defensive and top-to-bottom: it computes artifact paths, checks for existence or regex/content matches, and sets `RunCMake_TEST_FAILED` before returning on the first mismatch.

## Dependencies
Companion files: CMP0122-OLD-stderr.txt, CMP0122-OLD.cmake Nearest harness: `sources/cmake/Tests/RunCMake/UseSWIG/RunCMakeTest.cmake`

## Integration Points
It plugs into the local RunCMake driver as a post-configure or post-build oracle and is coupled to the case family through sibling `*.cmake`, `*-stdout.txt`, `*-stderr.txt`, or `*-result.txt` artifacts.

## Risks
These checks are sensitive to generator naming, path layout, XML/project formatting, and exact emitted file content; minor upstream changes can fail the test even when the high-level feature still works.

## Test/Build Signals
Commands seen: cmake_policy, file, list, if, string, endif Local companions: CMP0122-OLD-stderr.txt, CMP0122-OLD.cmake File snapshot: cmake_policy(VERSION 3.5) file(STRINGS "${RunCMake_TEST_BINARY_DIR}/CMP0122-library-name.txt" prefixes) list(GET prefixes 1 lib_prefix) if (lib_prefix) # prefix must be empty string (APPEND RunCMake_TEST_FAILED "\nFound unexpected prefix: '${lib_prefix}'.") en
