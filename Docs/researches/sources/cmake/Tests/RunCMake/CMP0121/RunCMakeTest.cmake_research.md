# Research: sources/cmake/Tests/RunCMake/CMP0121/RunCMakeTest.cmake

## Purpose
Top-level RunCMake driver for the `CMP0121` policy directory. It enumerates configuration/build subtests and defines any directory-specific execution helpers.

## Important APIs/Data Structures
Important commands and helpers: `include, foreach, run_cmake, endforeach`. Referenced test entries include `CMP0121-${subcommand}-WARN, CMP0121-${subcommand}-OLD, CMP0121-${subcommand}-NEW`.
Policy markers visible in this file: CMP0121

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
Test/build signals are encoded directly in the scheduled cases and helper options. Preview: `include(RunCMake) | foreach (subcommand IN ITEMS ERANGE GET INSERT REMOVE_AT SUBLIST-length SUBLIST-start) |   run_cmake(CMP0121-${subcommand}-WARN) |   run_cmake(CMP0121-${subcommand}-OLD) |   run_cmake(CMP0121-${subcommand}-NEW) | endforeach ()`.
Listed source size: 238 bytes.
