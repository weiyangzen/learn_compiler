# Research: sources/cmake/Tests/RunCMake/VerifyHeaderSets/VerifyInterfaceHeaderSets-check.cmake

## Purpose
This assertion script validates the `VerifyInterfaceHeaderSets-check.cmake` outcome by examining generated files, project metadata, or diagnostic state after the paired RunCMake scenario has executed.

## Important APIs/Data Structures
Primary CMake commands: function, set, if, string, return, endif, file, endfunction, check_file. Notable variables/properties: NOT, EXISTS, APPEND, PARENT_SCOPE, MATCHES, CMAKE_MATCH_1, NOLINTNEXTLINE, IWYU.

## Control Flow
Control flow is defensive and top-to-bottom: it computes artifact paths, checks for existence or regex/content matches, and sets `RunCMake_TEST_FAILED` before returning on the first mismatch.

## Dependencies
Companion files: a.h, debug.h, release.h, VerifyInterfaceHeaderSets.cmake Nearest harness: `sources/cmake/Tests/RunCMake/VerifyHeaderSets/RunCMakeTest.cmake`

## Integration Points
It plugs into the local RunCMake driver as a post-configure or post-build oracle and is coupled to the case family through sibling `*.cmake`, `*-stdout.txt`, `*-stderr.txt`, or `*-result.txt` artifacts.

## Risks
These checks are sensitive to generator naming, path layout, XML/project formatting, and exact emitted file content; minor upstream changes can fail the test even when the high-level feature still works.

## Test/Build Signals
Commands seen: function, set, if, string, return, endif, file, endfunction Local companions: a.h, debug.h, release.h, VerifyInterfaceHeaderSets.cmake File snapshot: function(check_file target filename) set(full_filename "${RunCMake_TEST_BINARY_DIR}/${target}_verify_interface_header_sets/${filename}") if(NOT EXISTS "${full_filename}") string(APPEND RunCMake_TEST_FAILED "File ${full_filename} should exist but does not\n") s
