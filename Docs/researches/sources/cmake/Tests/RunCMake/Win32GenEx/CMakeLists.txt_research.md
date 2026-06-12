# Research: sources/cmake/Tests/RunCMake/Win32GenEx/CMakeLists.txt

## Purpose
Directory entry point for the Win32 generator-expression test family. It is a thin adapter from the generic RunCMake harness into the selected scenario file.

## Important APIs/Data Structures
Uses `cmake_minimum_required`, `project(${RunCMake_TEST} NONE)`, and `include(${RunCMake_TEST}.cmake)`.

## Control Flow
Linear dispatch based on `RunCMake_TEST`.

## Dependencies
Depends on the RunCMake harness setting `RunCMake_TEST` to one of the local scenario stems.

## Integration Points
Allows the same folder to host `Win32GenEx`, `Win32GenEx-debug`, and `Win32GenEx-release` entry names.

## Risks
Minimal; failures here usually mean the harness selected a missing scenario name.

## Test/Build Signals
Configure success indicates only that the scenario include resolved.
