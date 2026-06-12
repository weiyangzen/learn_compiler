# Research: sources/cmake/Tests/RunCMake/XcodeProject/BundleLinkBundle.cmake

## Purpose

This CMake script defines a test scenario within the `XcodeProject` `RunCMake` suite. It encodes one focused configuration, policy, or generator behavior so the harness can verify CMake's handling of that case using a small, isolated project description.

## Important APIs and Data Structures

Primary CMake commands/macros used here are `enable_language`, `add_subdirectory`, `add_executable`, `target_link_libraries`, `set_target_properties`. Named targets or case identifiers exposed by the file include `MainBundle`.

## Control Flow

The script begins by establishing policy or language context required by the scenario. It then declares the minimal targets, commands, or properties needed to exercise the behavior under test. When CMake configures the directory, the resulting target graph or generated metadata becomes the observable output consumed by companion `-check.cmake` or `-stdout/-stderr/-result` files.

## Dependencies



## Integration Points

The file integrates into the CMake `XcodeProject` `RunCMake` regression suite rather than standing alone. It contributes one scenario node in the suite: the driver configures it, optional build steps execute it, and a companion output or check file validates the result.

## Risks

These tests are sensitive to generator-specific behavior, so seemingly small changes in emitted paths, project structure, policy defaults, or diagnostic wording can invalidate them. The directory-level coupling is high: renaming, moving, or changing nearby paired files without updating the harness will usually break the case.

## Test and Build Signals

Build and test signals are indirect: successful configure/generate, optional successful build or install, and successful comparison against companion `-check.cmake` or `-stdout/-stderr/-result` fixtures.
