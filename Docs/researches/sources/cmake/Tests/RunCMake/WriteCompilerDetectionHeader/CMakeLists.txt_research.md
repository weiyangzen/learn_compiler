# Research: sources/cmake/Tests/RunCMake/WriteCompilerDetectionHeader/CMakeLists.txt

## Purpose
Thin RunCMake entry point for the `WriteCompilerDetectionHeader` test family.

## Important APIs/Data Structures
Uses `cmake_minimum_required`, `project(${RunCMake_TEST} NONE)`, and scenario dispatch by include.

## Control Flow
Linear dispatch to the scenario file named by `RunCMake_TEST`.

## Dependencies
Depends on the shared harness and sibling scenario files.

## Integration Points
Allows each policy or argument-validation case to live as its own source file in the same directory.

## Risks
Minimal; most failures here are missing-file or naming issues rather than module regressions.

## Test/Build Signals
Configure success only proves the selected scenario file was loaded.
