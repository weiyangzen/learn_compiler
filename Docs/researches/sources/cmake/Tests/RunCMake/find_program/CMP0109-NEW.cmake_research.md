# Research: sources/cmake/Tests/RunCMake/find_program/CMP0109-NEW.cmake

## Purpose
- This is a narrow CMake regression script used by the `RunCMake` test suite to trigger one behavior and make the resulting control flow observable.
- The file is intentionally self-contained so that failures point to a single language or command feature rather than a larger project graph.

## Important APIs/Data Structures
- Primary CMake commands or callable entry points visible here: `cmake_policy()`, `include()`.
- Notable variables or symbolic tokens present in the file: `SET`, `CMP0109`, `NEW`.

## Control Flow
- The script is mostly declarative and relies on command evaluation order from top to bottom.

## Dependencies
- The file belongs to the `sources/cmake/Tests/RunCMake/find_program` subtree and therefore depends on the shared RunCMake testing conventions for that suite.
- Nearby companion artifacts in the same scenario include `sources/cmake/Tests/RunCMake/find_program/CMP0109-Common.cmake`, `sources/cmake/Tests/RunCMake/find_program/CMP0109-NEW-stdout.txt`, `sources/cmake/Tests/RunCMake/find_program/CMP0109-OLD-stderr.txt`, `sources/cmake/Tests/RunCMake/find_program/CMP0109-OLD-stdout.txt`.

## Integration Points
- The main integration point is the `RunCMake/find_program` harness, which executes or references this file as part of an isolated regression scenario.

## Risks
- Search-command tests are exposed to platform path semantics, environment inheritance, registry availability, and cache behavior, which can make failures host-dependent.

## Test/Build Signals
- This artifact contributes to `RunCMake/find_program` regression coverage, so its primary signal is whether the surrounding case continues to configure, build, or fail in the expected way.
- Command usage such as `cmake_policy()`, `include()` indicates whether the file contributes at configure time, script time, or post-build verification time.
