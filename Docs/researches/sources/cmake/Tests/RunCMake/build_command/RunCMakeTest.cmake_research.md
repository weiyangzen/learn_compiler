# Research: sources/cmake/Tests/RunCMake/build_command/RunCMakeTest.cmake

## Purpose

This `RunCMake` driver orchestrates the `build_command` test directory. It sets up test-specific binary directories, options, and build/install invocations so the surrounding `RunCMake` harness can configure scenarios in a repeatable way. The file is the top-level entry point for executing the directory's individual case scripts and for gating cases on generator or platform conditions exposed in the file itself.

## Important APIs and Data Structures

Primary CMake commands/macros used here are `include`, `unset`, `run_cmake`, `set`. Named targets or case identifiers exposed by the file include `ErrorsOFF`, `ErrorsON`, `BeforeProject`, `CMP0061-NEW`, `ParallelLevel`. Important state is carried through variables such as `RunCMake_TEST_OPTIONS`, which the `RunCMake` harness or generator consumes when configuring and executing the case.

## Control Flow

Each enabled scenario is configured through `run_cmake(...)`, often after setting `RunCMake_TEST_BINARY_DIR` and other harness variables. The overall flow is linear and case-oriented: set harness state, run one case, optionally build or inspect it, then unset or replace state before moving to the next case.

## Dependencies

It depends on the shared `RunCMake` test harness macros, especially `run_cmake(...)` and `run_cmake_command(...)` when those are referenced.

## Integration Points

The file integrates into the CMake `build_command` `RunCMake` regression suite rather than standing alone. It is the directory-level dispatcher that connects individual case files to the common harness and turns those declarative fixtures into actual configure/build/test executions.

## Risks

These tests are sensitive to generator-specific behavior, so seemingly small changes in emitted paths, project structure, policy defaults, or diagnostic wording can invalidate them. The directory-level coupling is high: renaming, moving, or changing nearby paired files without updating the harness will usually break the case.

## Test and Build Signals

The clearest test signals are the `run_cmake(...)` and `run_cmake_command(...)` calls, because each one corresponds to a configure/build/install/ctest step that must succeed or match a paired expected-output file.
