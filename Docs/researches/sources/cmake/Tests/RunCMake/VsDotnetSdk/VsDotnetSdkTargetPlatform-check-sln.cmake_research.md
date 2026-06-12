# Research: sources/cmake/Tests/RunCMake/VsDotnetSdk/VsDotnetSdkTargetPlatform-check-sln.cmake

## Purpose
This assertion script validates the `VsDotnetSdkTargetPlatform-check-sln.cmake` outcome by examining generated files, project metadata, or diagnostic state after the paired RunCMake scenario has executed.

## Important APIs/Data Structures
Primary CMake commands: set, if, string, return, endif, file, foreach, endforeach. Notable variables/properties: NOT, EXISTS, APPEND, STRINGS, LISTS, MATCHES, CPU.

## Control Flow
Control flow is defensive and top-to-bottom: it computes artifact paths, checks for existence or regex/content matches, and sets `RunCMake_TEST_FAILED` before returning on the first mismatch.

## Dependencies
Companion files: VsDotnetSdkTargetPlatform-check-slnx.cmake, VsDotnetSdkTargetPlatform-check.cmake, VsDotnetSdkTargetPlatform.cmake Nearest harness: `sources/cmake/Tests/RunCMake/VsDotnetSdk/RunCMakeTest.cmake`

## Integration Points
It plugs into the local RunCMake driver as a post-configure or post-build oracle and is coupled to the case family through sibling `*.cmake`, `*-stdout.txt`, `*-stderr.txt`, or `*-result.txt` artifacts.

## Risks
These checks are sensitive to generator naming, path layout, XML/project formatting, and exact emitted file content; minor upstream changes can fail the test even when the high-level feature still works.

## Test/Build Signals
Commands seen: set, if, string, return, endif, file, foreach, endforeach Local companions: VsDotnetSdkTargetPlatform-check-slnx.cmake, VsDotnetSdkTargetPlatform-check.cmake, VsDotnetSdkTargetPlatform.cmake File snapshot: set(slnFile ${RunCMake_TEST_BINARY_DIR}/VsDotnetSdkTargetPlatform.sln) if(NOT EXISTS "${slnFile}") string(APPEND RunCMake_TEST_FAILED "Solution file:\n" " ${slnFile}\n" "does not exist." ) return() endif() file(STRINGS "${slnFile}" lines) set(haveAnyCPU 0) for
