# Research: sources/cmake/Tests/RunCMake/VsDotnetSdk/DotnetSdkVariables-check.cmake

## Purpose
This assertion script validates the `DotnetSdkVariables-check.cmake` outcome by examining generated files, project metadata, or diagnostic state after the paired RunCMake scenario has executed.

## Important APIs/Data Structures
Primary CMake commands: set, foreach, if, return, endif, file, elseif, endforeach. Notable variables/properties: FALSE, NOT, EXISTS, STRINGS, LISTS, MATCHES, NET, TRUE.

## Control Flow
Control flow is defensive and top-to-bottom: it computes artifact paths, checks for existence or regex/content matches, and sets `RunCMake_TEST_FAILED` before returning on the first mismatch.

## Dependencies
Companion files: DotnetSdkVariables.cmake Nearest harness: `sources/cmake/Tests/RunCMake/VsDotnetSdk/RunCMakeTest.cmake`

## Integration Points
It plugs into the local RunCMake driver as a post-configure or post-build oracle and is coupled to the case family through sibling `*.cmake`, `*-stdout.txt`, `*-stderr.txt`, or `*-result.txt` artifacts.

## Risks
These checks are sensitive to generator naming, path layout, XML/project formatting, and exact emitted file content; minor upstream changes can fail the test even when the high-level feature still works.

## Test/Build Signals
Commands seen: set, foreach, if, return, endif, file, elseif, endforeach Local companions: DotnetSdkVariables.cmake File snapshot: set(files foo.csproj bar.csproj baz.csproj) set(inLib1 FALSE) set(dotnetSdkInLib1 FALSE) set(inLib2 FALSE) set(dotnetSdkWebInLib2 FALSE) set(inLib3 FALSE) set(classicProjInLib3 FALSE) foreach(file ${files}) set(csProjectFile ${RunCMake_TEST_BINARY_DIR}/${file}
