# Research: sources/cmake/Tests/RunCMake/CMP0129/RunCMakeTest.cmake

## Purpose
Top-level RunCMake driver for the `CMP0129` policy directory. It enumerates configuration/build subtests and defines any directory-specific execution helpers.

## Important APIs/Data Structures
Important commands and helpers: `set, include, run_cmake, if, endif`. Referenced test entries include `C-WARN, C-OLD, C-NEW, CXX-WARN, CXX-OLD, CXX-NEW, Fortran-WARN, Fortran-OLD, Fortran-NEW`.
Policy markers visible in this file: CMP0129

## Control Flow
The script includes the shared `RunCMake` harness, optionally defines wrappers around `run_cmake`, `run_cmake_with_options`, `run_cmake_command`, or `run_cmake_script`, then schedules the policy-mode cases in sequence.

## Dependencies
Depends on `RunCMake` plus every sibling test driver named in this file, and in some directories also depends on compiler, generator, Git, or platform guards.
Same-stem sibling artifacts in the listed batch: No same-stem sibling artifacts.

## Integration Points
This file is the integration pivot between CTest/RunCMake infrastructure and the per-case `.cmake` fixtures in the same directory.

## Risks
Ordering, guard conditions, or binary-dir setup mistakes can silently skip coverage or cause output files to be compared against the wrong build tree.

## Test/Build Signals
Test/build signals are encoded directly in the scheduled cases and helper options. Preview: `set(RunCMake_TEST_NO_CMP0129 ON) | include(RunCMake) | run_cmake(C-WARN) | run_cmake(C-OLD) | run_cmake(C-NEW) | run_cmake(CXX-WARN)`.
Listed source size: 269 bytes.
