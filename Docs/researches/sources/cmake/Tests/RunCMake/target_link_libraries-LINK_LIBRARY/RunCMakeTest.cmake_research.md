# Research: sources/cmake/Tests/RunCMake/target_link_libraries-LINK_LIBRARY/RunCMakeTest.cmake

## Purpose
Comprehensive harness for `$<LINK_LIBRARY:...>` feature expansion, policy CMP0156, Apple-specific link features, and WHOLE_ARCHIVE behavior.

## Important APIs/Data Structures
Defines `run_cmake_target(...)` for target-specific build checks, uses `run_cmake_with_options(...)` to vary policy settings, and computes platform-dependent library prefixes and suffixes for result validation.

## Control Flow
After generator and compiler guards, the script loops over CMP0156 policy modes, configures a build tree for each, builds a matrix of feature combinations, then runs platform-specific Apple and WHOLE_ARCHIVE scenarios when supported.

## Dependencies
Depends on the shared RunCMake module, sibling feature definition scripts, compiled C/ObjC sources, and verbose build output fixtures used by `*-check.cmake` validators.

## Integration Points
This is the entry point that turns declarative LINK_LIBRARY scenarios into concrete link lines that companion check scripts inspect.

## Risks
Coverage is intentionally platform- and compiler-gated, so unsupported environments can hide regressions until a suitable runner executes the suite.

## Test/Build Signals
Strong build/test signal because most subcases compile and link actual binaries before check scripts validate the produced link commands.
