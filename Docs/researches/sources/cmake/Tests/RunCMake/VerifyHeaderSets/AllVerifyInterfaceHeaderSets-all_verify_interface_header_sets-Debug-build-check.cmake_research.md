# Research: sources/cmake/Tests/RunCMake/VerifyHeaderSets/AllVerifyInterfaceHeaderSets-all_verify_interface_header_sets-Debug-build-check.cmake

## Purpose
This assertion script validates the `AllVerifyInterfaceHeaderSets-all_verify_interface_header_sets-Debug-build-check.cmake` outcome by examining generated files, project metadata, or diagnostic state after the paired RunCMake scenario has executed.

## Important APIs/Data Structures
Primary CMake commands: if, string, endif. Notable variables/properties: NOT, EXISTS, APPEND.

## Control Flow
Control flow is defensive and top-to-bottom: it computes artifact paths, checks for existence or regex/content matches, and sets `RunCMake_TEST_FAILED` before returning on the first mismatch.

## Dependencies
Nearest harness: `sources/cmake/Tests/RunCMake/VerifyHeaderSets/RunCMakeTest.cmake`

## Integration Points
It plugs into the local RunCMake driver as a post-configure or post-build oracle and is coupled to the case family through sibling `*.cmake`, `*-stdout.txt`, `*-stderr.txt`, or `*-result.txt` artifacts.

## Risks
These checks are sensitive to generator naming, path layout, XML/project formatting, and exact emitted file content; minor upstream changes can fail the test even when the high-level feature still works.

## Test/Build Signals
Commands seen: if, string, endif File snapshot: # A custom command is used to copy the header file from the source directory to # the binary directory. If the verification target was built, the custom # command should have been executed, and the file should be present in the # binary directory. if(NOT EXIST
