# Research: sources/cmake/Tests/RunCMake/XcodeProject-Device/CMakeLists.txt

## Purpose
Thin RunCMake entry point for the `XcodeProject-Device` test directory.

## Important APIs/Data Structures
Uses `cmake_minimum_required`, `project(${RunCMake_TEST} NONE)`, and include-based scenario dispatch.

## Control Flow
Loads the scenario file named by `RunCMake_TEST`.

## Dependencies
Depends on the RunCMake harness and sibling scenario files.

## Integration Points
Allows multiple Xcode device/project behavior cases to share one directory entry point.

## Risks
Minimal local logic.

## Test/Build Signals
Configure success means the scenario include resolved.
