# Research: sources/cmake/Tests/RunCMake/WriteBasicConfigVersionFile/All.cmake

## Purpose
Exhaustive configure-time regression script for `write_basic_config_version_file()`. It generates version-check scripts and replays them against a broad matrix of version and version-range combinations to verify compatibility, exactness, and suitability semantics.

## Important APIs/Data Structures
Defines helper functions/macros for preparing generated config-version files and checking `PACKAGE_VERSION_COMPATIBLE`, `PACKAGE_VERSION_EXACT`, and `PACKAGE_VERSION_UNSUITABLE`. It heavily uses `write_basic_config_version_file`, `include`, `foreach`, regex matching, and `message(SEND_ERROR)`.

## Control Flow
The script builds many generated `*ConfigVersion.cmake` files for each compatibility mode, sets up `PACKAGE_FIND_VERSION` or a version range, includes the generated file, and then asserts that the reported compatibility flags match a hard-coded expectation matrix. Because it is large, most of its logic is data-driven repetition rather than branching variety.

## Dependencies
Depends on the `WriteBasicConfigVersionFile` module and on internal variable contracts used by the generated config-version scripts. It also assumes stable range-parsing behavior for `PACKAGE_FIND_VERSION_*` variables.

## Integration Points
Triggered by `RunCMakeTest.cmake`; it is self-contained aside from the module under test and the generated temporary files in the binary tree.

## Risks
This is one of the heaviest scripts in the group at about 1031 lines, so it is more maintenance-heavy than the wrapper files around it. Small upstream semantic changes can require many expectation updates across the matrix.

## Test/Build Signals
The configure step itself is the test. Any unexpected compatibility flag causes `message(SEND_ERROR)` and fails the scenario; silence indicates the full expectation matrix matched.
