# Research: sources/cmake/Tests/RunCMake/cmake_language/defer_get_call_ids_invalid_directory.cmake

## Purpose
`sources/cmake/Tests/RunCMake/cmake_language/defer_get_call_ids_invalid_directory.cmake` belongs to
the `cmake_language()` RunCMake suite. It is an executable CMake test script or helper that drives
one scenario, setting variables, invoking CMake commands, and relying on the RunCMake harness to
compare observable outputs. The file is 141 bytes across approximately 2 line(s). Its leading non-
empty content is `add_subdirectory(defer_get_call_ids_invalid_directory) | cmake_language(DEFER
DIRECTORY defer_get_call_ids_invalid_directory GET_CALL_IDS var)`. Nearby assigned companions
include `defer_get_call_ids_invalid_directory-result.txt`, `defer_get_call_ids_invalid_directory-
stderr.txt`.

## Important APIs/Data Structures
prominent commands include `add_subdirectory`, `cmake_language` and the script relies on control
commands such as `cmake_language`. The relevant data structures are CMake variables, lists, and path
strings passed between commands.

## Control Flow
The script follows the normal CMake execution model: statements are evaluated top-to-bottom,
variables are expanded eagerly, and any failure propagates back to the RunCMake harness.

## Dependencies
The file depends on commands, includes, or helper contracts such as `add_subdirectory`,
`cmake_language`. In practice those dependencies are mediated by the `cmake_language()` RunCMake
suite rather than by a standalone build target. Assigned neighboring fixtures include
`defer_get_call_ids_invalid_directory-result.txt`, `defer_get_call_ids_invalid_directory-
stderr.txt`.

## Integration Points
This script integrates directly with the `cmake_language()` RunCMake suite. Depending on the file
name, it either acts as a top-level driver invoked by `RunCMakeTest.cmake` or as a helper/template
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
141 bytes over about 2 line(s), which is consistent with focused regression fixtures.
