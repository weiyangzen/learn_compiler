# Research: sources/cmake/Tests/RunCMake/XcFramework/CMakeLists.txt

## Purpose
Thin RunCMake entry point for the large XCFramework regression family.

## Important APIs/Data Structures
Uses `cmake_minimum_required`, `project(${RunCMake_TEST} NONE)`, and include-based dispatch.

## Control Flow
Loads the scenario file selected by `RunCMake_TEST`.

## Dependencies
Depends on the RunCMake harness and the many sibling scenario files in this directory.

## Integration Points
Provides a single directory entry for a very large matrix of creation/export/import cases.

## Risks
Minimal local logic; most failures here are scenario dispatch errors.

## Test/Build Signals
Configure success means the chosen scenario file resolved.
