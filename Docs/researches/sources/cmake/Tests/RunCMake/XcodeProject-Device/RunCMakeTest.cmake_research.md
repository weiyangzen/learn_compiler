# Research: sources/cmake/Tests/RunCMake/XcodeProject-Device/RunCMakeTest.cmake

## Purpose

This `RunCMake` driver orchestrates the `XcodeProject-Device` test directory. It sets up test-specific binary directories, options, and build/install invocations so the surrounding `RunCMake` harness can configure scenarios in a repeatable way. The file is the top-level entry point for executing the directory's individual case scripts and for gating cases on generator or platform conditions exposed in the file itself.

## Important APIs and Data Structures

Primary CMake commands/macros used here are `include`, `unset`, `if`, `set`, `file`, `run_cmake`, `run_cmake_command`, `endif`, `FIXME`, `function`. Named targets or case identifiers exposed by the file include `XcodeInstallIOS`, `XcodeBundles`, `XcodeTbdStub`, `XcodeIOSInstallCombined`, `XcodeIOSInstallCombinedPrune`, `XcodeIOSInstallCombinedSingleArch`, `XcodeMultiplatform`, `EffectivePlatformNameOFF`. Important state is carried through variables such as `RunCMake_TEST_BINARY_DIR`, `RunCMake_TEST_OPTIONS`, `RunCMake_TEST_NO_CLEAN`, `CMAKE_SYSTEM_NAME`, `CMAKE_INSTALL_PREFIX`, `CMAKE_IOS_INSTALL_COMBINED`, which the `RunCMake` harness or generator consumes when configuring and executing the case. The file defines helper functions `deployment_target_test`, `xctest_lookup_test`, `XcodeRemoveExcessiveISystemSDK`, `xctest_add_bundle_test` to factor repeated setup or assertions across related cases.

## Control Flow

The script first defines reusable helpers such as `deployment_target_test`, `xctest_lookup_test`, `XcodeRemoveExcessiveISystemSDK`, `xctest_add_bundle_test` for repeated setup. It then gates subsets of cases on generator, version, or platform conditions so unsupported combinations are skipped rather than failing spuriously. Each enabled scenario is configured through `run_cmake(...)`, often after setting `RunCMake_TEST_BINARY_DIR` and other harness variables. Where needed, the driver follows configuration with `run_cmake_command(...)` calls to build, install, or execute `ctest` against the generated tree. The overall flow is linear and case-oriented: set harness state, run one case, optionally build or inspect it, then unset or replace state before moving to the next case.

## Dependencies

It depends on the shared `RunCMake` test harness macros, especially `run_cmake(...)` and `run_cmake_command(...)` when those are referenced. Cases that invoke `ctest` depend on generated `CTestTestfile.cmake` metadata and an available `ctest` executable. Installation-oriented scenarios depend on CMake's install script generation and on predictable layout under the configured install prefix or `DESTDIR`.

## Integration Points

The file integrates into the CMake `XcodeProject-Device` `RunCMake` regression suite rather than standing alone. It is the directory-level dispatcher that connects individual case files to the common harness and turns those declarative fixtures into actual configure/build/test executions.

## Risks

These tests are sensitive to generator-specific behavior, so seemingly small changes in emitted paths, project structure, policy defaults, or diagnostic wording can invalidate them. Platform-gated Apple/Xcode cases are especially brittle because SDK availability, Xcode version behavior, code-signing defaults, and architecture support can differ across environments. Install-layout checks can fail on path normalization, configuration mismatch, or packaging changes even when the underlying build still succeeds. The directory-level coupling is high: renaming, moving, or changing nearby paired files without updating the harness will usually break the case.

## Test and Build Signals

The clearest test signals are the `run_cmake(...)` and `run_cmake_command(...)` calls, because each one corresponds to a configure/build/install/ctest step that must succeed or match a paired expected-output file. Important gating variables present here include `XCODE_VERSION`, `CMAKE_SYSTEM_NAME`, `CMAKE_IOS_INSTALL_COMBINED`, which indicate the environments or execution paths the driver expects.
