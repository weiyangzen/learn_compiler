# Research: sources/cmake/Tests/RunCMake/VS10ProjectUseDebugLibraries/RunCMakeTest.cmake

## Purpose
This directory-level RunCMake driver orchestrates 5 named scenarios for `VS10ProjectUseDebugLibraries` and adds build or verification steps for cases that cannot be validated at configure time alone.

## Important APIs/Data Structures
Primary helpers: cmake_minimum_required, include, run_cmake. Key harness variables/tokens: VERSION, CMP0091, OLD, CMP0162, NEW, WARN.

## Control Flow
Execution is sequential: it seeds RunCMake variables, dispatches `run_cmake*` cases, branches on generator/compiler capability checks, and invokes explicit build or test commands for scenarios that need generated artifacts or runtime output.

## Dependencies
Local entry file: `sources/cmake/Tests/RunCMake/VS10ProjectUseDebugLibraries/CMakeLists.txt` Named scenarios triggered here include CMP0091-OLD, Default-CMP0162-NEW, Default-CMP0162-WARN, Explicit-CMP0162-NEW, Explicit-CMP0162-OLD

## Integration Points
It is the integration hub for this directory: scenario fixtures, expected-output snapshots, and follow-up build checks all route through this driver.

## Risks
Ordering changes, generator gating mistakes, or stale case names can silently drop coverage or make expected artifacts unavailable to later checks.

## Test/Build Signals
Commands seen: cmake_minimum_required, include, run_cmake File snapshot: cmake_minimum_required(VERSION 3.29) include(RunCMake) run_cmake(CMP0091-OLD) run_cmake(Default-CMP0162-NEW) run_cmake(Default-CMP0162-WARN) run_cmake(Explicit-CMP0162-NEW) run_cmake(Explicit-CMP0162-OLD)
