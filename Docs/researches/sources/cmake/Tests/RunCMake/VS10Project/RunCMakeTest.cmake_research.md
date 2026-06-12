# Research: sources/cmake/Tests/RunCMake/VS10Project/RunCMakeTest.cmake

## Purpose
This directory-level RunCMake driver orchestrates 69 named scenarios for `VS10Project` and adds build or verification steps for cases that cannot be validated at configure time alone.

## Important APIs/Data Structures
Primary helpers: include, if, run_cmake, endif, run_cmake_with_options, block, set, endblock, else, function, file, run_cmake_command. Key harness variables/tokens: CMAKE_C_COMPILER_ID, STREQUAL, MSVC, AND, CMAKE_C_COMPILER_VERSION, VERSION_GREATER_EQUAL, NOT, MATCHES.

## Control Flow
Execution is sequential: it seeds RunCMake variables, dispatches `run_cmake*` cases, branches on generator/compiler capability checks, and invokes explicit build or test commands for scenarios that need generated artifacts or runtime output.

## Dependencies
Local entry file: `sources/cmake/Tests/RunCMake/VS10Project/CMakeLists.txt` Named scenarios triggered here include LanguageStandard, CustomCommandGenex, CustomCommandParallel, CustomCommandParallelDisable, VsCharacterSet, VsCharacterSet, VsCharacterSet, VsCsharpSourceGroup, VsCSharpCompilerOpts, ExplicitCMakeLists, InterfaceLibSources, NoImpLib

## Integration Points
It is the integration hub for this directory: scenario fixtures, expected-output snapshots, and follow-up build checks all route through this driver.

## Risks
Ordering changes, generator gating mistakes, or stale case names can silently drop coverage or make expected artifacts unavailable to later checks.

## Test/Build Signals
Commands seen: include, if, run_cmake, endif, run_cmake_with_options, block, set, endblock File snapshot: include(RunCMake) if(CMAKE_C_COMPILER_ID STREQUAL "MSVC" AND CMAKE_C_COMPILER_VERSION VERSION_GREATER_EQUAL 19.27) run_cmake(LanguageStandard) endif() run_cmake(CustomCommandGenex) if(NOT RunCMake_GENERATOR MATCHES "^Visual Studio 1[1-5] ") run_cmake(CustomCom
