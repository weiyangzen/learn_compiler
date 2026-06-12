# Research: sources/cmake/Tests/RunCMake/XcodeProject-Device/osx.cmake

## Purpose

This CMake script defines a test scenario within the `XcodeProject-Device` `RunCMake` suite. It encodes one focused configuration, policy, or generator behavior so the harness can verify CMake's handling of that case using a small, isolated project description.

## Important APIs and Data Structures

Primary CMake commands/macros used here are `set`, `find_program`, `if`, `message`, `endif`, `execute_process`. Important state is carried through variables such as `CMAKE_SYSTEM_NAME`, which the `RunCMake` harness or generator consumes when configuring and executing the case.

## Control Flow

Conditional branches and small helper functions keep the scenario aligned with platform- or generator-specific expectations while reusing repeated setup. When CMake configures the directory, the resulting target graph or generated metadata becomes the observable output consumed by companion `-check.cmake` or `-stdout/-stderr/-result` files.

## Dependencies



## Integration Points

The file integrates into the CMake `XcodeProject-Device` `RunCMake` regression suite rather than standing alone. It contributes one scenario node in the suite: the driver configures it, optional build steps execute it, and a companion output or check file validates the result.

## Risks

These tests are sensitive to generator-specific behavior, so seemingly small changes in emitted paths, project structure, policy defaults, or diagnostic wording can invalidate them. Platform-gated Apple/Xcode cases are especially brittle because SDK availability, Xcode version behavior, code-signing defaults, and architecture support can differ across environments. Because failure is often signaled by explicit CMake errors, any helper that misses an edge case may convert a diagnostic regression into an apparently unrelated hard failure. The directory-level coupling is high: renaming, moving, or changing nearby paired files without updating the harness will usually break the case.

## Test and Build Signals

Build and test signals are indirect: successful configure/generate, optional successful build or install, and successful comparison against companion `-check.cmake` or `-stdout/-stderr/-result` fixtures. This file specifically references `FATAL_ERROR`, `CMAKE_SYSTEM_NAME`, which hints at the exact policy, platform, or harness features under observation.
