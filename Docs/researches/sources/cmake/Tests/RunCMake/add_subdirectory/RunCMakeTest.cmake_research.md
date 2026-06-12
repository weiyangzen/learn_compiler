# Research: sources/cmake/Tests/RunCMake/add_subdirectory/RunCMakeTest.cmake

## Purpose

This `RunCMake` driver orchestrates the `add_subdirectory` test directory. It sets up test-specific binary directories, options, and build/install invocations so the surrounding `RunCMake` harness can configure scenarios in a repeatable way. The file is the top-level entry point for executing the directory's individual case scripts and for gating cases on generator or platform conditions exposed in the file itself.

## Important APIs and Data Structures

Primary CMake commands/macros used here are `include`, `run_cmake`, `set`, `unset`, `if`, `run_cmake_with_options`, `endif`, `macro`, `run_cmake_command`, `endmacro`. Named targets or case identifiers exposed by the file include `DoesNotExist`, `Missing`, `Function`, `System`, `ExcludeFromAll`, `ExcludeFromAll-build`, `ExcludeFromAll-build-sub`, `ExcludeFromAll-build-progress`. Important state is carried through variables such as `RunCMake_TEST_BINARY_DIR`, `RunCMake_TEST_OPTIONS`, `RunCMake_TEST_NO_CLEAN`, which the `RunCMake` harness or generator consumes when configuring and executing the case.

## Control Flow

It then gates subsets of cases on generator, version, or platform conditions so unsupported combinations are skipped rather than failing spuriously. Each enabled scenario is configured through `run_cmake(...)`, often after setting `RunCMake_TEST_BINARY_DIR` and other harness variables. Where needed, the driver follows configuration with `run_cmake_command(...)` calls to build, install, or execute `ctest` against the generated tree. The overall flow is linear and case-oriented: set harness state, run one case, optionally build or inspect it, then unset or replace state before moving to the next case.

## Dependencies

It depends on the shared `RunCMake` test harness macros, especially `run_cmake(...)` and `run_cmake_command(...)` when those are referenced. Xcode-oriented cases also depend on `xcodebuild` and on Apple platform SDK selection behaving as expected for the generator under test. Installation-oriented scenarios depend on CMake's install script generation and on predictable layout under the configured install prefix or `DESTDIR`.

## Integration Points

The file integrates into the CMake `add_subdirectory` `RunCMake` regression suite rather than standing alone. It is the directory-level dispatcher that connects individual case files to the common harness and turns those declarative fixtures into actual configure/build/test executions.

## Risks

These tests are sensitive to generator-specific behavior, so seemingly small changes in emitted paths, project structure, policy defaults, or diagnostic wording can invalidate them. Platform-gated Apple/Xcode cases are especially brittle because SDK availability, Xcode version behavior, code-signing defaults, and architecture support can differ across environments. Install-layout checks can fail on path normalization, configuration mismatch, or packaging changes even when the underlying build still succeeds. The directory-level coupling is high: renaming, moving, or changing nearby paired files without updating the harness will usually break the case.

## Test and Build Signals

The clearest test signals are the `run_cmake(...)` and `run_cmake_command(...)` calls, because each one corresponds to a configure/build/install/ctest step that must succeed or match a paired expected-output file.
