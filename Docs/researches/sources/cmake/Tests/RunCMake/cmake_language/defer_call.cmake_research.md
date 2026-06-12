# Research: sources/cmake/Tests/RunCMake/cmake_language/defer_call.cmake

## Purpose
`sources/cmake/Tests/RunCMake/cmake_language/defer_call.cmake` belongs to the `cmake_language()`
RunCMake suite. It is an executable CMake test script or helper that drives one scenario, setting
variables, invoking CMake commands, and relying on the RunCMake harness to compare observable
outputs. The file is 734 bytes across approximately 12 line(s). Its leading non-empty content is
`set(message_command "message") | set(final_message "This should not be printed because variable
evaluation is deferred too.") | cmake_language(DEFER CALL ${message_command} STATUS "First Deferred
Message")`. Nearby assigned companions include `defer_call-stderr.txt`, `defer_call-stdout.txt`,
`defer_call_add_subdirectory-result.txt`, `defer_call_add_subdirectory-stderr.txt`, and 28 more.

## Important APIs/Data Structures
prominent commands include `set`, `cmake_language`, `add_subdirectory`, `message` and the script
relies on control commands such as `cmake_language`, `message`. The relevant data structures are
CMake variables, lists, and path strings passed between commands.

## Control Flow
The script follows the normal CMake execution model: statements are evaluated top-to-bottom,
variables are expanded eagerly, and any failure propagates back to the RunCMake harness.

## Dependencies
The file depends on commands, includes, or helper contracts such as `set`, `cmake_language`,
`add_subdirectory`, `message`. In practice those dependencies are mediated by the `cmake_language()`
RunCMake suite rather than by a standalone build target. Assigned neighboring fixtures include
`defer_call-stderr.txt`, `defer_call-stdout.txt`, `defer_call_add_subdirectory-result.txt`,
`defer_call_add_subdirectory-stderr.txt`, and 28 more.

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
734 bytes over about 12 line(s), which is consistent with focused regression fixtures.
