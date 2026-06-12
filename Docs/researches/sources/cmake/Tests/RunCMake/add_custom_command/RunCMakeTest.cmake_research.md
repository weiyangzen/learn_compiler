# Research: sources/cmake/Tests/RunCMake/add_custom_command/RunCMakeTest.cmake

## Purpose

This `RunCMake` driver orchestrates the `add_custom_command` test directory. It sets up test-specific binary directories, options, and build/install invocations so the surrounding `RunCMake` harness can configure scenarios in a repeatable way. The file is the top-level entry point for executing the directory's individual case scripts and for gating cases on generator or platform conditions exposed in the file itself.

## Important APIs and Data Structures

Primary CMake commands/macros used here are `include`, `run_cmake`, `if`, `endif`, `set`, `run_cmake_command`, `unset`, `else`, `function`, `message`. Named targets or case identifiers exposed by the file include `CMP0175-OLD`, `CMP0175-WARN`, `CMP0175-NEW`, `AppendLiteralQuotes`, `AppendNoOutput`, `AppendNotOutput`, `BadArgument`, `BadByproduct`. Important state is carried through variables such as `RunCMake_TEST_BINARY_DIR`, `RunCMake_TEST_NO_CLEAN`, which the `RunCMake` harness or generator consumes when configuring and executing the case. The file defines helper functions `test_genex` to factor repeated setup or assertions across related cases.

## Control Flow

The script first defines reusable helpers such as `test_genex` for repeated setup. It then gates subsets of cases on generator, version, or platform conditions so unsupported combinations are skipped rather than failing spuriously. Each enabled scenario is configured through `run_cmake(...)`, often after setting `RunCMake_TEST_BINARY_DIR` and other harness variables. Where needed, the driver follows configuration with `run_cmake_command(...)` calls to build, install, or execute `ctest` against the generated tree. The overall flow is linear and case-oriented: set harness state, run one case, optionally build or inspect it, then unset or replace state before moving to the next case.

## Dependencies

It depends on the shared `RunCMake` test harness macros, especially `run_cmake(...)` and `run_cmake_command(...)` when those are referenced. The file is also coupled to sibling fixtures in `sources/cmake/Tests/RunCMake/add_custom_command`, notably `a.c`.

## Integration Points

The file integrates into the CMake `add_custom_command` `RunCMake` regression suite rather than standing alone. It is the directory-level dispatcher that connects individual case files to the common harness and turns those declarative fixtures into actual configure/build/test executions. Related listed files in the same directory include `a.c`, which form the immediate local context for this integration.

## Risks

These tests are sensitive to generator-specific behavior, so seemingly small changes in emitted paths, project structure, policy defaults, or diagnostic wording can invalidate them. Because failure is often signaled by explicit CMake errors, any helper that misses an edge case may convert a diagnostic regression into an apparently unrelated hard failure. The directory-level coupling is high: renaming, moving, or changing nearby paired files without updating the harness will usually break the case.

## Test and Build Signals

The clearest test signals are the `run_cmake(...)` and `run_cmake_command(...)` calls, because each one corresponds to a configure/build/install/ctest step that must succeed or match a paired expected-output file. Important gating variables present here include `SEND_ERROR`, which indicate the environments or execution paths the driver expects. Companion verification artifacts in the same directory include `a.c`.
