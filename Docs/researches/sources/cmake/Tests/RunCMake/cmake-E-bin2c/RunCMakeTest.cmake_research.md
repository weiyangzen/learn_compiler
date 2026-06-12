# Research: sources/cmake/Tests/RunCMake/cmake-E-bin2c/RunCMakeTest.cmake

## Purpose

This `RunCMake` driver orchestrates the `cmake-E-bin2c` test directory. It sets up test-specific binary directories, options, and build/install invocations so the surrounding `RunCMake` harness can configure scenarios in a repeatable way. The file is the top-level entry point for executing the directory's individual case scripts and for gating cases on generator or platform conditions exposed in the file itself.

## Important APIs and Data Structures

Primary CMake commands/macros used here are `include`, `function`, `string`, `run_cmake_command`, `endfunction`, `set`, `run_cmake_with_options`, `run_bin2c`, `file`, `if`. Named targets or case identifiers exposed by the file include `generate_binaries-build`, `too_many_files`, `arg_after_double_hyphen`, `input_noexist`, `output_not_a_dir`, `template_file_invalid_array_placeholder`, `template_file_invalid_length_placeholder`, `template_array_placeholder_without_file`. Important state is carried through variables such as `RunCMake_TEST_BINARY_DIR`, `RunCMake_TEST_NO_CLEAN`, which the `RunCMake` harness or generator consumes when configuring and executing the case. The file defines helper functions `run_bin2c` to factor repeated setup or assertions across related cases.

## Control Flow

The script first defines reusable helpers such as `run_bin2c` for repeated setup. It then gates subsets of cases on generator, version, or platform conditions so unsupported combinations are skipped rather than failing spuriously. Where needed, the driver follows configuration with `run_cmake_command(...)` calls to build, install, or execute `ctest` against the generated tree. The overall flow is linear and case-oriented: set harness state, run one case, optionally build or inspect it, then unset or replace state before moving to the next case.

## Dependencies

It depends on the shared `RunCMake` test harness macros, especially `run_cmake(...)` and `run_cmake_command(...)` when those are referenced.

## Integration Points

The file integrates into the CMake `cmake-E-bin2c` `RunCMake` regression suite rather than standing alone. It is the directory-level dispatcher that connects individual case files to the common harness and turns those declarative fixtures into actual configure/build/test executions.

## Risks

These tests are sensitive to generator-specific behavior, so seemingly small changes in emitted paths, project structure, policy defaults, or diagnostic wording can invalidate them. The directory-level coupling is high: renaming, moving, or changing nearby paired files without updating the harness will usually break the case.

## Test and Build Signals

The clearest test signals are the `run_cmake(...)` and `run_cmake_command(...)` calls, because each one corresponds to a configure/build/install/ctest step that must succeed or match a paired expected-output file.
