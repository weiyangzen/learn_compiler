# Research: sources/cmake/Tests/RunCMake/UseSWIG/RunCMakeTest.cmake

## Purpose
This directory-level RunCMake driver orchestrates 15 named scenarios for `UseSWIG` and adds build or verification steps for cases that cannot be validated at configure time alone.

## Important APIs/Data Structures
Primary helpers: include, run_cmake, if, macro, set, run_cmake_command, unset, endmacro, run_cmake_target, block, endblock, endif. Key harness variables/tokens: CMP0078, WARN, OLD, NEW, CMP0086, CMAKE_COMMAND, ARGN, CONFIG.

## Control Flow
Execution is sequential: it seeds RunCMake variables, dispatches `run_cmake*` cases, branches on generator/compiler capability checks, and invokes explicit build or test commands for scenarios that need generated artifacts or runtime output.

## Dependencies
Local entry file: `sources/cmake/Tests/RunCMake/UseSWIG/CMakeLists.txt` Named scenarios triggered here include CMP0078-WARN, CMP0078-OLD, CMP0078-NEW, CMP0086-WARN, ${test}-${subtest}, CMP0086-OLD, CMP0086-OLD, CMP0086-NEW, CMP0086-NEW, SetPOSTFIX, SetPOSTFIX-build, SetPOSTFIX-run

## Integration Points
It is the integration hub for this directory: scenario fixtures, expected-output snapshots, and follow-up build checks all route through this driver.

## Risks
Ordering changes, generator gating mistakes, or stale case names can silently drop coverage or make expected artifacts unavailable to later checks.

## Test/Build Signals
Commands seen: include, run_cmake, if, macro, set, run_cmake_command, unset, endmacro File snapshot: include(RunCMake) run_cmake(CMP0078-WARN) run_cmake(CMP0078-OLD) run_cmake(CMP0078-NEW) run_cmake(CMP0086-WARN) if (CMake_TEST_FindPython2 OR CMake_TEST_FindPython3) macro(run_cmake_target test subtest target) set(RunCMake_TEST_BINARY_DIR ${RunCMake_BINARY_DIR
