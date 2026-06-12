# Research: sources/cmake/Tests/RunCMake/target_compile_options/RunCMakeTest.cmake

## Purpose
Harness for `target_compile_options(...)` keyword validation, CMP0101 BEFORE semantics, and option ordering in verbose builds.

## Important APIs/Data Structures
Combines `run_cmake(...)`, a local `run_cmake_target(...)` macro, and `run_cmake_with_options(...)` to configure projects and build selected targets for output checks.

## Control Flow
The script runs configure-only error cases first, conditionally exercises compiler/generator-dependent BEFORE semantics, and builds the custom-order scenario under a verbose configuration.

## Dependencies
Depends on the RunCMake helpers, sibling scenario scripts, and build-log fixtures checked against emitted compiler command ordering.

## Integration Points
Provides the suite-level control flow that turns option-order scenarios into real compiler invocations for comparison.

## Risks
Verbose-output comparisons are compiler- and generator-sensitive, so portability guards intentionally leave some matrices untested on certain runners.

## Test/Build Signals
Useful build-backed coverage for option ordering and policy behavior, especially on GNU/Clang-style toolchains.
