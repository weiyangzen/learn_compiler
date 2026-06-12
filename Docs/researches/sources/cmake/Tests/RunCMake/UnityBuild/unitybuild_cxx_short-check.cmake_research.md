# Research: sources/cmake/Tests/RunCMake/UnityBuild/unitybuild_cxx_short-check.cmake

## Purpose
This assertion script validates the `unitybuild_cxx_short-check.cmake` outcome by examining generated files, project metadata, or diagnostic state after the paired RunCMake scenario has executed.

## Important APIs/Data Structures
Primary CMake commands: set, if, elseif, endif, return. Notable variables/properties: MATCHES, NOT, EXISTS.

## Control Flow
Control flow is defensive and top-to-bottom: it computes artifact paths, checks for existence or regex/content matches, and sets `RunCMake_TEST_FAILED` before returning on the first mismatch.

## Dependencies
Companion files: unitybuild_cxx_short.cmake

## Integration Points
It plugs into the local RunCMake driver as a post-configure or post-build oracle and is coupled to the case family through sibling `*.cmake`, `*-stdout.txt`, `*-stderr.txt`, or `*-result.txt` artifacts.

## Risks
These checks are sensitive to generator naming, path layout, XML/project formatting, and exact emitted file content; minor upstream changes can fail the test even when the high-level feature still works.

## Test/Build Signals
Commands seen: set, if, elseif, endif, return Local companions: unitybuild_cxx_short.cmake File snapshot: set(subdir ".o") if (RunCMake_GENERATOR MATCHES "Visual Studio") set(subdir "CMakeFiles") elseif (RunCMake_GENERATOR MATCHES "(Borland Makefiles|Watcom WMake)") set(subdir "_o") endif () set(unitybuild_cxx "${RunCMake_TEST_BINARY_DIR}/${subdir}/9bc0d702/Unity/
