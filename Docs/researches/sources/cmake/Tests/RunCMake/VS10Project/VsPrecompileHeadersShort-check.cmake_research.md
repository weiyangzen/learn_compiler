# Research: sources/cmake/Tests/RunCMake/VS10Project/VsPrecompileHeadersShort-check.cmake

## Purpose
This assertion script validates the `VsPrecompileHeadersShort-check.cmake` outcome by examining generated files, project metadata, or diagnostic state after the paired RunCMake scenario has executed.

## Important APIs/Data Structures
Primary CMake commands: set, if, return, endif, file, foreach, endforeach. Notable variables/properties: NOT, EXISTS, PCH, STRINGS, LISTS, MATCHES.

## Control Flow
Control flow is defensive and top-to-bottom: it computes artifact paths, checks for existence or regex/content matches, and sets `RunCMake_TEST_FAILED` before returning on the first mismatch.

## Dependencies
Companion files: VsPrecompileHeadersShort.cmake Nearest harness: `sources/cmake/Tests/RunCMake/VS10Project/RunCMakeTest.cmake`

## Integration Points
It plugs into the local RunCMake driver as a post-configure or post-build oracle and is coupled to the case family through sibling `*.cmake`, `*-stdout.txt`, `*-stderr.txt`, or `*-result.txt` artifacts.

## Risks
These checks are sensitive to generator naming, path layout, XML/project formatting, and exact emitted file content; minor upstream changes can fail the test even when the high-level feature still works.

## Test/Build Signals
Commands seen: set, if, return, endif, file, foreach, endforeach Local companions: VsPrecompileHeadersShort.cmake File snapshot: set(pch_header "CMakeFiles/9bc0d702/Debug/cmake_pch.hxx") set(pch_source [=[CMakeFiles\\9bc0d702\\cmake_pch.cxx]=]) if(NOT EXISTS "${RunCMake_TEST_BINARY_DIR}/${pch_header}") set(RunCMake_TEST_FAILED "Generated PCH header ${pch_header} does not exist.") return
