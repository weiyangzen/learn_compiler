# Research: sources/cmake/Tests/RunCMake/CMP0153/RunCMakeTest.cmake

## Purpose
Top-level RunCMake driver for the `CMP0153` policy directory. It enumerates configuration/build subtests and defines any directory-specific execution helpers.

## Important APIs/Data Structures
Important commands and helpers: `include, function, run_cmake_command, endfunction, run_cmp0153`. Referenced test entries include `${name}`.
Policy markers visible in this file: CMP0153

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
Test/build signals are encoded directly in the scheduled cases and helper options. Preview: `include(RunCMake) | function(run_cmp0153 name) |   run_cmake_command(${name} ${CMAKE_COMMAND} -P "${RunCMake_SOURCE_DIR}/${name}.cmake") | endfunction() | run_cmp0153(CMP0153-WARN) | run_cmp0153(CMP0153-OLD)`.
Listed source size: 225 bytes.
