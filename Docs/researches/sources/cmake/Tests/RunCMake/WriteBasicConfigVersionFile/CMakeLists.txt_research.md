# Research: sources/cmake/Tests/RunCMake/WriteBasicConfigVersionFile/CMakeLists.txt

## Purpose
Thin RunCMake entry point for the `WriteBasicConfigVersionFile` scenario directory.

## Important APIs/Data Structures
Uses `cmake_minimum_required`, `project(${RunCMake_TEST} NONE)`, and scenario dispatch via `include(${RunCMake_TEST}.cmake)`.

## Control Flow
Linear include based on the harness-selected test name.

## Dependencies
Depends on `RunCMake_TEST` and the sibling scenario files.

## Integration Points
Lets one directory host multiple independent module regression cases.

## Risks
Minimal; only broken scenario-name plumbing tends to fail here.

## Test/Build Signals
Configure success confirms the chosen scenario file was found.
