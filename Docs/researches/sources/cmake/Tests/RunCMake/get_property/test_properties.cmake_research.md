# Research: sources/cmake/Tests/RunCMake/get_property/test_properties.cmake

## Purpose
- This script probes one `get_property()` or related property-access behavior. It verifies scope names, missing-argument handling, or property visibility across CMake entities.
- The test is organized as an executable specification for property lookup rules rather than as reusable project logic.

## Important APIs/Data Structures
- Primary CMake commands or callable entry points visible here: `function()`, `set()`, `if()`, `endif()`, `get_test_property()`, `get_property()`, `message()`, `endfunction()`, `include()`, `add_test()`.
- Notable variables or symbolic tokens present in the file: `DIRECTORY`, `TEST`, `PROPERTY`, `NAME`, `COMMAND`, `CMAKE_COMMAND`, `PROPERTIES`, `CMAKE_BINARY_DIR`.

## Control Flow
- Control flow is driven by `if()` branches; diagnostic `message()` assertions.

## Dependencies
- The file belongs to the `sources/cmake/Tests/RunCMake/get_property` subtree and therefore depends on the shared RunCMake testing conventions for that suite.
- Nearby companion artifacts in the same scenario include `sources/cmake/Tests/RunCMake/get_property/test_properties`, `sources/cmake/Tests/RunCMake/get_property/test_properties-stderr.txt`.

## Integration Points
- The main integration point is the `RunCMake/get_property` harness, which executes or references this file as part of an isolated regression scenario.

## Risks
- The main risk is semantic drift between the test's narrow expectation and the broader CMake behavior it is intended to pin down.

## Test/Build Signals
- This artifact contributes to `RunCMake/get_property` regression coverage, so its primary signal is whether the surrounding case continues to configure, build, or fail in the expected way.
- Visible self-checks include MESSAGE: get_test_property: -->${gtp_val}<--; MESSAGE: get_property: -->${gp_val}<--, showing that the script encodes its own pass/fail conditions.
- Command usage such as `function()`, `set()`, `if()`, `endif()`, `get_test_property()`, `get_property()` indicates whether the file contributes at configure time, script time, or post-build verification time.
