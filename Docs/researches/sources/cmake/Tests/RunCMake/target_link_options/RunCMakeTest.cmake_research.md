# Research: sources/cmake/Tests/RunCMake/target_link_options/RunCMakeTest.cmake

## Purpose
Harness for `target_link_options(...)`, including plain LINK_OPTIONS propagation, LINKER/SHELL expansion, device-link generator expressions, and CMP0099 behavior.

## Important APIs/Data Structures
Defines `run_cmake_target(...)` to build named targets from preserved binary trees and toggles `RunCMake_TEST_OUTPUT_MERGE`, `RunCMake_TEST_OPTIONS`, and verbose flags to capture linker command lines.

## Control Flow
The script configures scenario projects, then builds specific targets whose link lines are validated by sibling check scripts; compiler, generator, and CUDA guards decide which matrices run.

## Dependencies
Depends on `RunCMake`, a working C compiler, optional CUDA support, sibling scenario scripts, and `*-check.cmake` plus `*-result.txt` fixtures.

## Integration Points
Provides the orchestrating layer between declarative link-option scenarios and build-log-based assertions in the RunCMake suite.

## Risks
Because many assertions rely on verbose linker output, unsupported generators or tolerant compilers like Intel can mask invalid option propagation.

## Test/Build Signals
High-confidence regression signal: cases configure and build real targets, then validate emitted link commands and policy-sensitive behavior.
