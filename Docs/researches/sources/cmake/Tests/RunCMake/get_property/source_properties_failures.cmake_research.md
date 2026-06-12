# Research: sources/cmake/Tests/RunCMake/get_property/source_properties_failures.cmake

## Purpose
- This script probes one `get_property()` or related property-access behavior. It verifies scope names, missing-argument handling, or property visibility across CMake entities.
- The test is organized as an executable specification for property lookup rules rather than as reusable project logic.

## Important APIs/Data Structures
- Primary CMake commands or callable entry points visible here: `set_source_files_properties()`, `get_property()`, `get_source_file_property()`.
- Notable variables or symbolic tokens present in the file: `DIRECTORY`, `PROPERTIES`, `COMPILE_DEFINITIONS`, `TARGET_DIRECTORY`.

## Control Flow
- The script is mostly declarative and relies on command evaluation order from top to bottom.

## Dependencies
- The file belongs to the `sources/cmake/Tests/RunCMake/get_property` subtree and therefore depends on the shared RunCMake testing conventions for that suite.
- Nearby companion artifacts in the same scenario include `sources/cmake/Tests/RunCMake/get_property/source_properties.cmake`, `sources/cmake/Tests/RunCMake/get_property/source_properties_failures-result.txt`, `sources/cmake/Tests/RunCMake/get_property/source_properties_failures-stderr.txt`.

## Integration Points
- The main integration point is the `RunCMake/get_property` harness, which executes or references this file as part of an isolated regression scenario.

## Risks
- The main risk is semantic drift between the test's narrow expectation and the broader CMake behavior it is intended to pin down.

## Test/Build Signals
- This artifact contributes to `RunCMake/get_property` regression coverage, so its primary signal is whether the surrounding case continues to configure, build, or fail in the expected way.
- Command usage such as `set_source_files_properties()`, `get_property()`, `get_source_file_property()` indicates whether the file contributes at configure time, script time, or post-build verification time.
