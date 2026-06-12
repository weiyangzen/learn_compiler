# Research: sources/cmake/Tests/RunCMake/XcodeProject-Device/XCTestAddBundle.cmake

## Purpose

This CMake script defines a test scenario within the `XcodeProject-Device` `RunCMake` suite. It encodes one focused configuration, policy, or generator behavior so the harness can verify CMake's handling of that case using a small, isolated project description.

## Important APIs and Data Structures

Primary CMake commands/macros used here are `enable_language`, `set`, `find_package`, `add_executable`, `xctest_add_bundle`, `macro`, `endmacro`, `xctest_add_test`, `if`, `message`. Named targets or case identifiers exposed by the file include `TestedApp`.

## Control Flow

The script begins by establishing policy or language context required by the scenario. It then declares the minimal targets, commands, or properties needed to exercise the behavior under test. Conditional branches and small helper functions keep the scenario aligned with platform- or generator-specific expectations while reusing repeated setup. When CMake configures the directory, the resulting target graph or generated metadata becomes the observable output consumed by companion `-check.cmake` or `-stdout/-stderr/-result` files.

## Dependencies

Cases that invoke `ctest` depend on generated `CTestTestfile.cmake` metadata and an available `ctest` executable.

## Integration Points

The file integrates into the CMake `XcodeProject-Device` `RunCMake` regression suite rather than standing alone. It contributes one scenario node in the suite: the driver configures it, optional build steps execute it, and a companion output or check file validates the result.

## Risks

These tests are sensitive to generator-specific behavior, so seemingly small changes in emitted paths, project structure, policy defaults, or diagnostic wording can invalidate them. Because failure is often signaled by explicit CMake errors, any helper that misses an edge case may convert a diagnostic regression into an apparently unrelated hard failure. The directory-level coupling is high: renaming, moving, or changing nearby paired files without updating the harness will usually break the case.

## Test and Build Signals

Build and test signals are indirect: successful configure/generate, optional successful build or install, and successful comparison against companion `-check.cmake` or `-stdout/-stderr/-result` fixtures. This file specifically references `FATAL_ERROR`, which hints at the exact policy, platform, or harness features under observation.
