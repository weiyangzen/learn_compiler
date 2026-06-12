# Research: sources/cmake/Tests/RunCMake/create_test_sourcelist/Discovery.cmake

## Purpose
`sources/cmake/Tests/RunCMake/create_test_sourcelist/Discovery.cmake` belongs to the
`create_test_sourcelist()` RunCMake suite. It is an executable CMake test script or helper that
drives one scenario, setting variables, invoking CMake commands, and relying on the RunCMake harness
to compare observable outputs. The file is 285 bytes across approximately 18 line(s). Its leading
non-empty content is `enable_language(C) | enable_testing() | create_test_sourcelist(DRIVER_SRCS`.
Nearby assigned companions include `Discovery-test-stdout.txt`.

## Important APIs/Data Structures
prominent commands include `enable_language`, `enable_testing`, `create_test_sourcelist`,
`add_executable`, and 1 more. The relevant data structures are CMake variables, lists, and path
strings passed between commands.

## Control Flow
The script follows the normal CMake execution model: statements are evaluated top-to-bottom,
variables are expanded eagerly, and any failure propagates back to the RunCMake harness.

## Dependencies
The file depends on commands, includes, or helper contracts such as `enable_language`,
`enable_testing`, `create_test_sourcelist`, `add_executable`, and 1 more. In practice those
dependencies are mediated by the `create_test_sourcelist()` RunCMake suite rather than by a
standalone build target. Assigned neighboring fixtures include `Discovery-test-stdout.txt`.

## Integration Points
This script integrates directly with the `create_test_sourcelist()` RunCMake suite. Depending on the
file name, it either acts as a top-level driver invoked by `RunCMakeTest.cmake` or as a
helper/template consumed by a scenario script in the same directory.

## Risks
Key risks are that the script inherits CMake-language pitfalls such as eager variable expansion,
list splitting, and host-specific command behavior; because the file participates in a larger
fixture set, renaming or relocating it would silently break lookup-by-convention even if the content
stayed the same.

## Test/Build Signals
Useful test/build signals include location under `sources/cmake/Tests/RunCMake/` marks it as test
infrastructure rather than production CMake code; the assigned peer set in the same directory shows
the scenario is part of a matrix rather than an isolated one-off fixture; the file currently weighs
285 bytes over about 18 line(s), which is consistent with focused regression fixtures.
