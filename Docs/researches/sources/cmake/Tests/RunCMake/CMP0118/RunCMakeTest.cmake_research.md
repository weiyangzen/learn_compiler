# Research: sources/cmake/Tests/RunCMake/CMP0118/RunCMakeTest.cmake

## Purpose
Top-level RunCMake driver for the `CMP0118` policy directory. It enumerates configuration/build subtests and defines any directory-specific execution helpers.

## Important APIs/Data Structures
Important commands and helpers: `include, run_cmake`. Referenced test entries include `GenInSubdir-OLD, GenInSubdir-WARN, GenInSubdir-NEW, CMP0118-OLD-Test1, CMP0118-OLD-Test1b, CMP0118-OLD-Test2, CMP0118-OLD-Test2b, CMP0118-OLD-Test2c, CMP0118-OLD-Test2d, CMP0118-OLD-Test3, CMP0118-OLD-Test3b, CMP0118-OLD-Test4, CMP0118-OLD-Test4b, CMP0118-OLD-Test5, CMP0118-OLD-Test6, CMP0118-OLD-Test7, CMP0118-OLD-Test8, CMP0118-OLD-Test8b, CMP0118-OLD-Test9, CMP0118-OLD-Test9b` and more.
Policy markers visible in this file: CMP0118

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
Test/build signals are encoded directly in the scheduled cases and helper options. Preview: `include(RunCMake) | run_cmake(GenInSubdir-OLD) | run_cmake(GenInSubdir-WARN) | run_cmake(GenInSubdir-NEW) | run_cmake(CMP0118-OLD-Test1) | run_cmake(CMP0118-OLD-Test1b)`.
Listed source size: 2261 bytes.
