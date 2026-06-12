# Research: sources/cmake/Tests/RunCMake/XcodeProject-Device/XcodeIOSInstallCombined.cmake

## Purpose

This CMake script defines a test scenario within the `XcodeProject-Device` `RunCMake` suite. It encodes one focused configuration, policy, or generator behavior so the harness can verify CMake's handling of that case using a small, isolated project description.

## Important APIs and Data Structures

Primary CMake commands/macros used here are `enable_language`, `set`, `if`, `elseif`, `endif`, `message`, `add_executable`, `install`, `add_library`, `set_target_properties`. Named targets or case identifiers exposed by the file include `foo_app`, `foo_static`, `foo_shared`, `foo_bundle`, `foo_framework`, `foo_app BUNDLE DESTINATION bin`, `foo_static ARCHIVE DESTINATION lib`, `foo_shared LIBRARY DESTINATION lib`.

## Control Flow

The script begins by establishing policy or language context required by the scenario. It then declares the minimal targets, commands, or properties needed to exercise the behavior under test. Install rules are attached where the scenario needs to validate generated installation scripts or deployed bundle layout. Conditional branches and small helper functions keep the scenario aligned with platform- or generator-specific expectations while reusing repeated setup. When CMake configures the directory, the resulting target graph or generated metadata becomes the observable output consumed by companion `-check.cmake` or `-stdout/-stderr/-result` files.

## Dependencies

Installation-oriented scenarios depend on CMake's install script generation and on predictable layout under the configured install prefix or `DESTDIR`. The file is also coupled to sibling fixtures in `sources/cmake/Tests/RunCMake/XcodeProject-Device`, notably `XcodeIOSInstallCombined-cmakeinstall-check.cmake`, `XcodeIOSInstallCombined-install-check.cmake`, `XcodeIOSInstallCombinedPrune-install-check.cmake`, `XcodeIOSInstallCombinedPrune-install-stdout.txt`, `XcodeIOSInstallCombinedPrune.cmake`.

## Integration Points

The file integrates into the CMake `XcodeProject-Device` `RunCMake` regression suite rather than standing alone. It contributes one scenario node in the suite: the driver configures it, optional build steps execute it, and a companion output or check file validates the result. Related listed files in the same directory include `XcodeIOSInstallCombined-cmakeinstall-check.cmake`, `XcodeIOSInstallCombined-install-check.cmake`, `XcodeIOSInstallCombinedPrune-install-check.cmake`, `XcodeIOSInstallCombinedPrune-install-stdout.txt`, `XcodeIOSInstallCombinedPrune.cmake`, which form the immediate local context for this integration.

## Risks

These tests are sensitive to generator-specific behavior, so seemingly small changes in emitted paths, project structure, policy defaults, or diagnostic wording can invalidate them. Platform-gated Apple/Xcode cases are especially brittle because SDK availability, Xcode version behavior, code-signing defaults, and architecture support can differ across environments. Install-layout checks can fail on path normalization, configuration mismatch, or packaging changes even when the underlying build still succeeds. Because failure is often signaled by explicit CMake errors, any helper that misses an edge case may convert a diagnostic regression into an apparently unrelated hard failure. The directory-level coupling is high: renaming, moving, or changing nearby paired files without updating the harness will usually break the case.

## Test and Build Signals

Build and test signals are indirect: successful configure/generate, optional successful build or install, and successful comparison against companion `-check.cmake` or `-stdout/-stderr/-result` fixtures. This file specifically references `FATAL_ERROR`, `XCODE_VERSION`, which hints at the exact policy, platform, or harness features under observation. Companion verification artifacts in the same directory include `XcodeIOSInstallCombined-cmakeinstall-check.cmake`, `XcodeIOSInstallCombined-install-check.cmake`, `XcodeIOSInstallCombinedPrune-install-check.cmake`, `XcodeIOSInstallCombinedPrune-install-stdout.txt`.
