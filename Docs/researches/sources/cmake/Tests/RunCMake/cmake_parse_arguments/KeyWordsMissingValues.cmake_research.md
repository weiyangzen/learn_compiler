# Research: sources/cmake/Tests/RunCMake/cmake_parse_arguments/KeyWordsMissingValues.cmake

## Purpose
`sources/cmake/Tests/RunCMake/cmake_parse_arguments/KeyWordsMissingValues.cmake` belongs to the
`cmake_parse_arguments()` RunCMake suite. It is an executable CMake test script or helper that
drives one scenario, setting variables, invoking CMake commands, and relying on the RunCMake harness
to compare observable outputs. The file is 4095 bytes across approximately 133 line(s). Its leading
non-empty content is `include(${CMAKE_CURRENT_LIST_DIR}/test_utils.cmake) | # No keywords that miss
any values, _KEYWORDS_MISSING_VALUES should not be defined | cmake_parse_arguments(PREF "" "P1" "P2"
P1 p1 P2 p2_a p2_b)`.

## Important APIs/Data Structures
prominent commands include `include`, `cmake_parse_arguments`, `TEST`, `set`. The relevant data
structures are CMake variables, lists, and path strings passed between commands.

## Control Flow
The script follows the normal CMake execution model: statements are evaluated top-to-bottom,
variables are expanded eagerly, and any failure propagates back to the RunCMake harness.

## Dependencies
The file depends on commands, includes, or helper contracts such as `include`,
`cmake_parse_arguments`, `TEST`, `set`, and 1 more. In practice those dependencies are mediated by
the `cmake_parse_arguments()` RunCMake suite rather than by a standalone build target.

## Integration Points
This script integrates directly with the `cmake_parse_arguments()` RunCMake suite. Depending on the
file name, it either acts as a top-level driver invoked by `RunCMakeTest.cmake` or as a
helper/template consumed by a scenario script in the same directory.

## Risks
Key risks are that the script inherits CMake-language pitfalls such as eager variable expansion,
list splitting, and host-specific command behavior; because the file participates in a larger
fixture set, renaming or relocating it would silently break lookup-by-convention even if the content
stayed the same.

## Test/Build Signals
Useful test/build signals include location under `sources/cmake/Tests/RunCMake/` marks it as test
infrastructure rather than production CMake code; the file currently weighs 4095 bytes over about
133 line(s), which is consistent with focused regression fixtures.
