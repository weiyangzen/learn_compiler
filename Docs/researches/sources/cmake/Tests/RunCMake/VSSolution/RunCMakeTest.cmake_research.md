# Research: sources/cmake/Tests/RunCMake/VSSolution/RunCMakeTest.cmake

## Purpose
This directory-level RunCMake driver orchestrates 17 named scenarios for `VSSolution` and adds build or verification steps for cases that cannot be validated at configure time alone.

## Important APIs/Data Structures
Primary helpers: cmake_minimum_required, include, if, set, else, endif, run_cmake, run_cmake_with_options. Key harness variables/tokens: VERSION, MATCHES, CMAKE_CURRENT_LIST_DIR, CMP0143, WARN, OLD, DCMAKE_POLICY_DEFAULT_CMP0143, NEW.

## Control Flow
Execution is sequential: it seeds RunCMake variables, dispatches `run_cmake*` cases, branches on generator/compiler capability checks, and invokes explicit build or test commands for scenarios that need generated artifacts or runtime output.

## Dependencies
Local entry file: `sources/cmake/Tests/RunCMake/VSSolution/CMakeLists.txt` Named scenarios triggered here include DeployEnabled, OnePre, OnePost, MorePre, MorePost, PrePost, Override1, Override2, Override3, SolutionItems, StartupProject, StartupProjectMissing

## Integration Points
It is the integration hub for this directory: scenario fixtures, expected-output snapshots, and follow-up build checks all route through this driver.

## Risks
Ordering changes, generator gating mistakes, or stale case names can silently drop coverage or make expected artifacts unavailable to later checks.

## Test/Build Signals
Commands seen: cmake_minimum_required, include, if, set, else, endif, run_cmake, run_cmake_with_options Local companions: solution_parsing.cmake File snapshot: cmake_minimum_required(VERSION 4.0) include(RunCMake) if(RunCMake_GENERATOR MATCHES "Visual Studio 1[4-7]") include(${CMAKE_CURRENT_LIST_DIR}/solution_parsing.cmake) set(sln_ext "sln") else() set(sln_ext "slnx") endif() run_cmake(DeployEnabled) run_cmake(OnePr
