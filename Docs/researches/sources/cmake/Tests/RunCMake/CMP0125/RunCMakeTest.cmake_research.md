# Research: sources/cmake/Tests/RunCMake/CMP0125/RunCMakeTest.cmake

## Purpose
Top-level RunCMake driver for the `CMP0125` policy directory. It enumerates configuration/build subtests and defines any directory-specific execution helpers.

## Important APIs/Data Structures
Important commands and helpers: `include, file, set, run_cmake_with_options`. Referenced test entries include `CMP0125-find_file-OLD, CMP0125-find_file-NEW, CMP0125-find_path-OLD, CMP0125-find_path-NEW, CMP0125-find_program-OLD, CMP0125-find_program-NEW, CMP0125-find_library-OLD, CMP0125-find_library-NEW`.
Policy markers visible in this file: CMP0125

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
Test/build signals are encoded directly in the scheduled cases and helper options. Preview: `include(RunCMake) | file(WRITE "${RunCMake_BINARY_DIR}/file.txt" "") | file(CHMOD "${RunCMake_BINARY_DIR}/file.txt" PERMISSIONS OWNER_EXECUTE OWNER_READ OWNER_WRITE) | set(options -DRELATIVE_PATH=relative -DABSOLUTE_PATH=/absolute |   -DRELATIVE_PATH_WITH_TYPE`.
Listed source size: 2069 bytes.
