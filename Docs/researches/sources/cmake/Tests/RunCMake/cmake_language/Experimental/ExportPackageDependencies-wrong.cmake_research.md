# Research: sources/cmake/Tests/RunCMake/cmake_language/Experimental/ExportPackageDependencies-wrong.cmake

## Purpose
`sources/cmake/Tests/RunCMake/cmake_language/Experimental/ExportPackageDependencies-wrong.cmake`
belongs to the `cmake_language()` RunCMake suite. It is an executable CMake test script or helper
that drives one scenario, setting variables, invoking CMake commands, and relying on the RunCMake
harness to compare observable outputs. The file is 661 bytes across approximately 21 line(s). Its
leading non-empty content is `set(CMAKE_EXPERIMENTAL_EXPORT_PACKAGE_DEPENDENCIES |
"01234567-0123-0123-0123-0123456789ab") | cmake_language(GET_EXPERIMENTAL_FEATURE_ENABLED`. Nearby
assigned companions include `ExportPackageDependencies-wrong-stderr.txt`.

## Important APIs/Data Structures
prominent commands include `set`, `cmake_language`, `if`, `message`, and 1 more and the script
relies on control commands such as `cmake_language`, `message`. The relevant data structures are
CMake variables, lists, and path strings passed between commands.

## Control Flow
The script follows the normal CMake execution model: statements are evaluated top-to-bottom,
variables are expanded eagerly, and any failure propagates back to the RunCMake harness.

## Dependencies
The file depends on commands, includes, or helper contracts such as `set`, `cmake_language`, `if`,
`message`, and 1 more. In practice those dependencies are mediated by the `cmake_language()`
RunCMake suite rather than by a standalone build target. Assigned neighboring fixtures include
`ExportPackageDependencies-wrong-stderr.txt`.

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
661 bytes over about 21 line(s), which is consistent with focused regression fixtures.
