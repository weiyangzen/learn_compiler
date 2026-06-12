# Research: sources/cmake/Tests/RunCMake/VS10Project/VsCSharpCustomTags-check.cmake

## Purpose
This assertion script validates the `VsCSharpCustomTags-check.cmake` outcome by examining generated files, project metadata, or diagnostic state after the paired RunCMake scenario has executed.

## Important APIs/Data Structures
Primary CMake commands: set, if, return, endif, file, foreach, string, message, endforeach. Notable variables/properties: NOT, EXISTS, VS_CSHARP_, STRINGS, TOUPPER, FALSE, LISTS, MATCHES.

## Control Flow
Control flow is defensive and top-to-bottom: it computes artifact paths, checks for existence or regex/content matches, and sets `RunCMake_TEST_FAILED` before returning on the first mismatch.

## Dependencies
Companion files: VsCSharpCustomTags-stderr.txt, VsCSharpCustomTags.cmake Nearest harness: `sources/cmake/Tests/RunCMake/VS10Project/RunCMakeTest.cmake`

## Integration Points
It plugs into the local RunCMake driver as a post-configure or post-build oracle and is coupled to the case family through sibling `*.cmake`, `*-stdout.txt`, `*-stderr.txt`, or `*-result.txt` artifacts.

## Risks
These checks are sensitive to generator naming, path layout, XML/project formatting, and exact emitted file content; minor upstream changes can fail the test even when the high-level feature still works.

## Test/Build Signals
Commands seen: set, if, return, endif, file, foreach, string, message Local companions: VsCSharpCustomTags-stderr.txt, VsCSharpCustomTags.cmake File snapshot: set(csProjectFile "${RunCMake_TEST_BINARY_DIR}/foo.csproj") if(NOT EXISTS "${csProjectFile}") set(RunCMake_TEST_FAILED "Project file ${csProjectFile} does not exist.") return() endif() # test VS_CSHARP_* for the following extensions set(fileExtensions "cs" "pn
