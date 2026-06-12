# Research: sources/cmake/Tests/RunCMake/VerifyHeaderSets/RunCMakeTest.cmake

## Purpose
This directory-level RunCMake driver orchestrates 13 named scenarios for `VerifyHeaderSets` and adds build or verification steps for cases that cannot be validated at configure time alone.

## Important APIs/Data Structures
Primary helpers: include, function, if, set, endif, run_cmake_command, endfunction, list, run_cmake, unset, run_cmake_build. Key harness variables/tokens: NOT, BUILD_CONFIG, CMAKE_COMMAND, DCMAKE_VERIFY_INTERFACE_HEADER_SETS, APPEND, DCMAKE_BUILD_TYPE, STREQUAL, CMP0209.

## Control Flow
Execution is sequential: it seeds RunCMake variables, dispatches `run_cmake*` cases, branches on generator/compiler capability checks, and invokes explicit build or test commands for scenarios that need generated artifacts or runtime output.

## Dependencies
Local entry file: `sources/cmake/Tests/RunCMake/VerifyHeaderSets/CMakeLists.txt` Named scenarios triggered here include VerifyInterfaceHeaderSets, VerifyInterfaceHeaderSetsObjC, AllVerifyInterfaceHeaderSets, VerifyInterfaceHeaderSetsNonexistent, VerifyInterfaceHeaderSets-CMP0209-NEW, VerifyInterfaceHeaderSets-CMP0209-OLD, VerifyInterfaceHeaderSets-CMP0209-WARN, VerifyPrivateHeaderSets, VerifyPrivateHeaderSetsObjC, AllVerifyPrivateHeaderSets, VerifyPrivateHeaderSetsNonexistent, VerifyEmptyHeaderSets

## Integration Points
It is the integration hub for this directory: scenario fixtures, expected-output snapshots, and follow-up build checks all route through this driver.

## Risks
Ordering changes, generator gating mistakes, or stale case names can silently drop coverage or make expected artifacts unavailable to later checks.

## Test/Build Signals
Commands seen: include, function, if, set, endif, run_cmake_command, endfunction, list File snapshot: include(RunCMake) function(run_cmake_build name verifyType target) if(NOT BUILD_CONFIG) set(BUILD_CONFIG Debug) endif() set(RunCMake_TEST_BINARY_DIR ${RunCMake_BINARY_DIR}/${name}-build) set(RunCMake_TEST_NO_CLEAN 1) run_cmake_command(${name}-${target}-${BUILD
