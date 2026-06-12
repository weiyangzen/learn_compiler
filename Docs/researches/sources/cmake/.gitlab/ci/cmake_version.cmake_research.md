# Research: sources/cmake/.gitlab/ci/cmake_version.cmake

## Purpose
Tiny CMake script that loads the project version definition and prints the computed `CMake_VERSION` for shell automation.

## Important APIs/Data Structures
- Primary CMake commands: include, message

## Control Flow
- Main branching/iteration points: include("${CMake_SOURCE_DIR}/Source/CMakeVersion.cmake")
- Flow is mostly declarative: values are set during parse time and later consumed by the configure, build, test, or install stages.

## Dependencies
- External/runtime dependencies mentioned in the file: CMake

## Integration Points
- Referenced by these in-scope files: sources/cmake/.gitlab/ci/cmake_version.sh

## Risks
- Primary risk is configuration drift: these files are mostly glue, so stale version pins or mismatched assumptions can break many jobs at once.

## Test/Build Signals
- Signal is mainly indirect: later configure/build/test jobs fail if this file provides bad inputs.

