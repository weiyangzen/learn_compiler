# Research: sources/cmake/Tests/RunCMake/VS10Project/VsPackageReferences-check.cmake

## Purpose
This assertion script validates the `VsPackageReferences-check.cmake` outcome by examining generated files, project metadata, or diagnostic state after the paired RunCMake scenario has executed.

## Important APIs/Data Structures
Primary CMake commands: set, if, return, endif, file, foreach, message, else, endforeach, break. Notable variables/properties: NOT, EXISTS, INSTALL, SFML, FALSE, STRINGS, LISTS, MATCHES.

## Control Flow
Control flow is defensive and top-to-bottom: it computes artifact paths, checks for existence or regex/content matches, and sets `RunCMake_TEST_FAILED` before returning on the first mismatch.

## Dependencies
Companion files: VsPackageReferences.cmake Nearest harness: `sources/cmake/Tests/RunCMake/VS10Project/RunCMakeTest.cmake`

## Integration Points
It plugs into the local RunCMake driver as a post-configure or post-build oracle and is coupled to the case family through sibling `*.cmake`, `*-stdout.txt`, `*-stderr.txt`, or `*-result.txt` artifacts.

## Risks
These checks are sensitive to generator naming, path layout, XML/project formatting, and exact emitted file content; minor upstream changes can fail the test even when the high-level feature still works.

## Test/Build Signals
Commands seen: set, if, return, endif, file, foreach, message, else Local companions: VsPackageReferences.cmake File snapshot: set(vcProjectFile "${RunCMake_TEST_BINARY_DIR}/foo.vcxproj") if(NOT EXISTS "${vcProjectFile}") set(RunCMake_TEST_FAILED "Project file foo.vcxproj does not exist.") return() endif() set(installProjectFile "${RunCMake_TEST_BINARY_DIR}/INSTALL.vcxproj") if(NOT EX
