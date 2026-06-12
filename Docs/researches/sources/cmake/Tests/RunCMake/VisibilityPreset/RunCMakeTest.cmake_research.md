# Research: sources/cmake/Tests/RunCMake/VisibilityPreset/RunCMakeTest.cmake

## Purpose
This directory-level RunCMake driver orchestrates 2 named scenarios for `VisibilityPreset` and adds build or verification steps for cases that cannot be validated at configure time alone.

## Important APIs/Data Structures
Primary helpers: include, run_cmake. Key harness variables/tokens: CMP0063, NEW.

## Control Flow
Execution is sequential: it seeds RunCMake variables, dispatches `run_cmake*` cases, branches on generator/compiler capability checks, and invokes explicit build or test commands for scenarios that need generated artifacts or runtime output.

## Dependencies
Local entry file: `sources/cmake/Tests/RunCMake/VisibilityPreset/CMakeLists.txt` Named scenarios triggered here include PropertyTypo, CMP0063-NEW

## Integration Points
It is the integration hub for this directory: scenario fixtures, expected-output snapshots, and follow-up build checks all route through this driver.

## Risks
Ordering changes, generator gating mistakes, or stale case names can silently drop coverage or make expected artifacts unavailable to later checks.

## Test/Build Signals
Commands seen: include, run_cmake File snapshot: include(RunCMake) run_cmake(PropertyTypo) run_cmake(CMP0063-NEW)
