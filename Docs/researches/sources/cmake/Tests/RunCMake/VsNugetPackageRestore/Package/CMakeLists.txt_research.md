# Research: sources/cmake/Tests/RunCMake/VsNugetPackageRestore/Package/CMakeLists.txt

## Purpose
Entry-point CMakeLists for the `VsNugetPackageRestore` RunCMake case. It exists only to set a minimum version, declare the placeholder project, and dispatch to the test-specific include named by `RunCMake_TEST`.

## Important APIs/Data Structures
Uses `cmake_minimum_required`, `project(${RunCMake_TEST} NONE)`, and `include(${RunCMake_TEST}.cmake)`. The only meaningful data input is the harness-controlled `RunCMake_TEST` variable.

## Control Flow
Configuration is linear: create a no-language project and include the scenario file selected by the outer RunCMake harness.

## Dependencies
Depends on the RunCMake infrastructure to define `RunCMake_TEST` and provide sibling `*.cmake` scenario files.

## Integration Points
This is the adapter between the generic RunCMake driver and the specific NuGet restore test scenario in `VsNugetPackageRestore.cmake`.

## Risks
Almost no local risk beyond the implicit contract that the harness passes a valid scenario name.

## Test/Build Signals
Configure success mainly proves that the scenario include resolved; failures usually surface as missing include errors before any NuGet-specific logic runs.
