# Research: sources/cmake/Tests/FindPackageCpsTest/include/cxx/cmincludetest/cxxonly.h

## Purpose
This file declares headers/macros that shape compilation behavior in the surrounding build test; is consumed from the nearby build script `sources/cmake/Tests/FindPackageCpsTest/CMakeLists.txt`.

## Important APIs/Data Structures
- The file is intentionally small; its important interface is the exported/compiled symbol surface consumed by the surrounding test harness.

## Control Flow
- The file contributes compile-time control flow by changing declarations, includes, or macro state for translation units that include it.

## Dependencies
- Build integration is described by `sources/cmake/Tests/FindPackageCpsTest/CMakeLists.txt`.

## Integration Points
- It integrates with `find_package` behavior tests by consuming compile definitions, include paths, or imported targets emitted by mock package configs.

## Risks
- Header-only fixtures can create subtle platform/compiler differences because include order and macro propagation matter.

## Test/Build Signals
- Build success is mediated by the nearby CMake script `sources/cmake/Tests/FindPackageCpsTest/CMakeLists.txt`.
