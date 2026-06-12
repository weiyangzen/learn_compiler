# Research: sources/cmake/Tests/RunCMake/get_property/BadFileSet.cmake

## Purpose
- This script probes one `get_property()` or related property-access behavior. It verifies scope names, missing-argument handling, or property visibility across CMake entities.
- The test is organized as an executable specification for property lookup rules rather than as reusable project logic.

## Important APIs/Data Structures
- Primary CMake commands or callable entry points visible here: `add_library()`, `get_property()`.
- Notable variables or symbolic tokens present in the file: `FOO`, `INTERFACE`, `FILE_SET`, `TARGET`, `PROPERTY`.

## Control Flow
- The script is mostly declarative and relies on command evaluation order from top to bottom.

## Dependencies
- The file belongs to the `sources/cmake/Tests/RunCMake/get_property` subtree and therefore depends on the shared RunCMake testing conventions for that suite.
- Nearby companion artifacts in the same scenario include `sources/cmake/Tests/RunCMake/get_property/BadFileSet-result.txt`, `sources/cmake/Tests/RunCMake/get_property/BadFileSet-stderr.txt`, `sources/cmake/Tests/RunCMake/get_property/BadFileSetTarget-result.txt`, `sources/cmake/Tests/RunCMake/get_property/BadFileSetTarget-stderr.txt`.

## Integration Points
- The main integration point is the `RunCMake/get_property` harness, which executes or references this file as part of an isolated regression scenario.

## Risks
- The main risk is semantic drift between the test's narrow expectation and the broader CMake behavior it is intended to pin down.

## Test/Build Signals
- This artifact contributes to `RunCMake/get_property` regression coverage, so its primary signal is whether the surrounding case continues to configure, build, or fail in the expected way.
- Command usage such as `add_library()`, `get_property()` indicates whether the file contributes at configure time, script time, or post-build verification time.
