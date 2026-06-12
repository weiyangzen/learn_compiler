# Research: sources/cmake/Tests/RunCMake/CMP0150/RunCMakeTest.cmake

## Purpose
Top-level RunCMake driver for the `CMP0150` policy directory. It enumerates configuration/build subtests and defines any directory-specific execution helpers.

## Important APIs/Data Structures
Important commands and helpers: `include, function, set, run_cmake, run_cmake_command, endfunction, test_CMP0150, run_cmake_script`. Referenced test entries include `CMP0150-${val}, CMP0150-${val}-build, CMP0150-NEW-resolve`.
Policy markers visible in this file: CMP0150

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
Test/build signals are encoded directly in the scheduled cases and helper options. Preview: `include(RunCMake) | function(test_CMP0150 val) |   set(RunCMake_TEST_BINARY_DIR ${RunCMake_BINARY_DIR}/${val}-build) |   run_cmake(CMP0150-${val}) |   set(RunCMake_TEST_NO_CLEAN TRUE) |   # Some git versions write clone messages to stderr. These would cause th`.
Listed source size: 526 bytes.
