# Research: sources/cmake/Tests/RunCMake/cmake_path/REPLACE_EXTENSION.cmake

## Purpose
`sources/cmake/Tests/RunCMake/cmake_path/REPLACE_EXTENSION.cmake` belongs to the `cmake_path()`
RunCMake suite. It is an executable CMake test script or helper that drives one scenario, setting
variables, invoking CMake commands, and relying on the RunCMake harness to compare observable
outputs. The file is 1757 bytes across approximately 58 line(s). Its leading non-empty content is
`include ("${RunCMake_SOURCE_DIR}/check_errors.cmake") | unset (errors) | set (path "a/b/c.e.f")`.
Nearby assigned companions include `REPLACE_EXTENSION-OUTPUT_VARIABLE-invalid-arg-result.txt`,
`REPLACE_EXTENSION-OUTPUT_VARIABLE-no-arg-result.txt`, `REPLACE_EXTENSION-unexpected-arg-
result.txt`, `REPLACE_EXTENSION-wrong-path-result.txt`.

## Important APIs/Data Structures
prominent commands include `include`, `unset`, `set`, `cmake_path`, and 4 more and the script relies
on control commands such as `if`. The relevant data structures are CMake variables, lists, and path
strings passed between commands.

## Control Flow
Execution is top-to-bottom and scenario-driven. It uses branching or iteration to cover multiple
variants from one script. Any mismatch is surfaced through `message(FATAL_ERROR)`, command failure,
or the `RunCMake_TEST_FAILED` variable depending on the harness contract.

## Dependencies
The file depends on commands, includes, or helper contracts such as `include`, `unset`, `set`,
`cmake_path`, and 4 more. In practice those dependencies are mediated by the `cmake_path()` RunCMake
suite rather than by a standalone build target. Assigned neighboring fixtures include
`REPLACE_EXTENSION-OUTPUT_VARIABLE-invalid-arg-result.txt`, `REPLACE_EXTENSION-OUTPUT_VARIABLE-no-
arg-result.txt`, `REPLACE_EXTENSION-unexpected-arg-result.txt`, `REPLACE_EXTENSION-wrong-path-
result.txt`.

## Integration Points
This script integrates directly with the `cmake_path()` RunCMake suite. Depending on the file name,
it either acts as a top-level driver invoked by `RunCMakeTest.cmake` or as a helper/template
consumed by a scenario script in the same directory.

## Risks
Key risks are that the script inherits CMake-language pitfalls such as eager variable expansion,
list splitting, and host-specific command behavior; because the file participates in a larger
fixture set, renaming or relocating it would silently break lookup-by-convention even if the content
stayed the same.

## Test/Build Signals
Useful test/build signals include location under `sources/cmake/Tests/RunCMake/` marks it as test
infrastructure rather than production CMake code; the assigned peer set in the same directory shows
the scenario is part of a matrix rather than an isolated one-off fixture; the file currently weighs
1757 bytes over about 58 line(s), which is consistent with focused regression fixtures.
