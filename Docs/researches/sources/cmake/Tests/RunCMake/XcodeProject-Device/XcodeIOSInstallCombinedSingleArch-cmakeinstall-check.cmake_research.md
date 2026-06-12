# Research: sources/cmake/Tests/RunCMake/XcodeProject-Device/XcodeIOSInstallCombinedSingleArch-cmakeinstall-check.cmake

## Purpose

This check script validates post-configure or post-build state for the `XcodeIOSInstallCombinedSingleArch-cmakeinstall-check.cmake` case. In the `RunCMake` layout it acts as the assertion layer that inspects generated files, build products, or Xcode project metadata after the main scenario has run, tying the case to `XcodeIOSInstallCombined.cmake`, `XcodeIOSInstallCombinedSingleArch.cmake`.

## Important APIs and Data Structures

Primary CMake commands/macros used here are `include`. The check logic is structurally paired with sibling scenario files such as `XcodeIOSInstallCombined.cmake`, `XcodeIOSInstallCombinedSingleArch.cmake`.

## Control Flow

Control flow is assertion-driven. The script imports any local helper modules it needs, inspects generated files or build artifacts in `RunCMake_TEST_BINARY_DIR`, and records failure by setting `RunCMake_TEST_FAILED` or by triggering a CMake error path when an expected attribute, file, or message is absent. The flow usually consists of a small number of deterministic checks rather than iterative build logic.

## Dependencies

Local includes such as `${CMAKE_CURRENT_LIST_DIR}/XcodeIOSInstallCombinedSingleArch-install-check.cmake` provide helper assertions or reusable scenario fragments. Installation-oriented scenarios depend on CMake's install script generation and on predictable layout under the configured install prefix or `DESTDIR`. The file is also coupled to sibling fixtures in `sources/cmake/Tests/RunCMake/XcodeProject-Device`, notably `XcodeIOSInstallCombined.cmake`, `XcodeIOSInstallCombinedSingleArch.cmake`.

## Integration Points

The file integrates into the CMake `XcodeProject-Device` `RunCMake` regression suite rather than standing alone. It connects a generated build tree back to the harness by translating filesystem or project-file observations into pass/fail state. Related listed files in the same directory include `XcodeIOSInstallCombined.cmake`, `XcodeIOSInstallCombinedSingleArch.cmake`, which form the immediate local context for this integration.

## Risks

These tests are sensitive to generator-specific behavior, so seemingly small changes in emitted paths, project structure, policy defaults, or diagnostic wording can invalidate them. Install-layout checks can fail on path normalization, configuration mismatch, or packaging changes even when the underlying build still succeeds. The directory-level coupling is high: renaming, moving, or changing nearby paired files without updating the harness will usually break the case.

## Test and Build Signals

A passing signal is the absence of `RunCMake_TEST_FAILED` or explicit CMake error emission after the script inspects the generated tree. Failing signals are usually missing files, missing attributes, or unexpected text matches. Companion verification artifacts in the same directory include `XcodeIOSInstallCombined.cmake`, `XcodeIOSInstallCombinedSingleArch.cmake`.
