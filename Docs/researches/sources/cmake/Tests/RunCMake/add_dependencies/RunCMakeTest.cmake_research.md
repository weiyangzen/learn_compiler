# Research: sources/cmake/Tests/RunCMake/add_dependencies/RunCMakeTest.cmake

## Purpose

This `RunCMake` driver orchestrates the `add_dependencies` test directory. It sets up test-specific binary directories, options, and build/install invocations so the surrounding `RunCMake` harness can configure scenarios in a repeatable way. The file is the top-level entry point for executing the directory's individual case scripts and for gating cases on generator or platform conditions exposed in the file itself.

## Important APIs and Data Structures

Primary CMake commands/macros used here are `include`, `run_cmake`. Named targets or case identifiers exposed by the file include `NoArgs`, `NoTarget`, `NoDependencies`, `ReadOnlyProperty`, `RetrieveDependencies`.

## Control Flow

Each enabled scenario is configured through `run_cmake(...)`, often after setting `RunCMake_TEST_BINARY_DIR` and other harness variables. The overall flow is linear and case-oriented: set harness state, run one case, optionally build or inspect it, then unset or replace state before moving to the next case.

## Dependencies

It depends on the shared `RunCMake` test harness macros, especially `run_cmake(...)` and `run_cmake_command(...)` when those are referenced. The file is also coupled to sibling fixtures in `sources/cmake/Tests/RunCMake/add_dependencies`, notably `a.c`.

## Integration Points

The file integrates into the CMake `add_dependencies` `RunCMake` regression suite rather than standing alone. It is the directory-level dispatcher that connects individual case files to the common harness and turns those declarative fixtures into actual configure/build/test executions. Related listed files in the same directory include `a.c`, which form the immediate local context for this integration.

## Risks

These tests are sensitive to generator-specific behavior, so seemingly small changes in emitted paths, project structure, policy defaults, or diagnostic wording can invalidate them. The directory-level coupling is high: renaming, moving, or changing nearby paired files without updating the harness will usually break the case.

## Test and Build Signals

The clearest test signals are the `run_cmake(...)` and `run_cmake_command(...)` calls, because each one corresponds to a configure/build/install/ctest step that must succeed or match a paired expected-output file. Companion verification artifacts in the same directory include `a.c`.
