# Research: sources/cmake/Tests/RunCMake/VsDotnetSdk/RunCMakeTest.cmake

## Purpose
This directory-level RunCMake driver orchestrates 10 named scenarios for `VsDotnetSdk` and adds build or verification steps for cases that cannot be validated at configure time alone.

## Important APIs/Data Structures
Primary helpers: cmake_minimum_required, include, if, set, else, endif, run_cmake, function, file, run_cmake_command, endfunction, run_VsDotnetSdk. Key harness variables/tokens: VERSION, MATCHES, REMOVE_RECURSE, MAKE_DIRECTORY, CMAKE_COMMAND, CASE.

## Control Flow
Execution is sequential: it seeds RunCMake variables, dispatches `run_cmake*` cases, branches on generator/compiler capability checks, and invokes explicit build or test commands for scenarios that need generated artifacts or runtime output.

## Dependencies
Local entry file: `sources/cmake/Tests/RunCMake/VsDotnetSdk/CMakeLists.txt` Named scenarios triggered here include VsDotnetSdkStartupObject, VsDotnetSdkDefines, DotnetSdkVariables, VsDotnetSdkXamlFiles, VsDotnetSdkAssemblyName, VsDotnetSdkConfigurations, VsDotnetSdkTargetPlatform, VsDotnetSdk, VsDotnetSdk-build, ${CASE}-build

## Integration Points
It is the integration hub for this directory: scenario fixtures, expected-output snapshots, and follow-up build checks all route through this driver.

## Risks
Ordering changes, generator gating mistakes, or stale case names can silently drop coverage or make expected artifacts unavailable to later checks.

## Test/Build Signals
Commands seen: cmake_minimum_required, include, if, set, else, endif, run_cmake, function File snapshot: cmake_minimum_required(VERSION 4.0) include(RunCMake) if(RunCMake_GENERATOR MATCHES "Visual Studio 1[4-7]") set(sln_ext "sln") else() set(sln_ext "slnx") endif() run_cmake(VsDotnetSdkStartupObject) run_cmake(VsDotnetSdkDefines) run_cmake(DotnetSdkVariables) ru
