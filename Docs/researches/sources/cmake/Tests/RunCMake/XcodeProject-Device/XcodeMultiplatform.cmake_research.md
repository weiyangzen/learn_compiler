# Research: sources/cmake/Tests/RunCMake/XcodeProject-Device/XcodeMultiplatform.cmake

## Purpose

This CMake script defines a test scenario within the `XcodeProject-Device` `RunCMake` suite. It encodes one focused configuration, policy, or generator behavior so the harness can verify CMake's handling of that case using a small, isolated project description.

## Important APIs and Data Structures

Primary CMake commands/macros used here are `enable_language`, `set_property`, `set`, `add_library`, `add_executable`, `target_link_libraries`, `install`. Named targets or case identifiers exposed by the file include `main`, `library`, `library ARCHIVE DESTINATION lib`.

## Control Flow

The script begins by establishing policy or language context required by the scenario. It then declares the minimal targets, commands, or properties needed to exercise the behavior under test. Install rules are attached where the scenario needs to validate generated installation scripts or deployed bundle layout. When CMake configures the directory, the resulting target graph or generated metadata becomes the observable output consumed by companion `-check.cmake` or `-stdout/-stderr/-result` files.

## Dependencies

Installation-oriented scenarios depend on CMake's install script generation and on predictable layout under the configured install prefix or `DESTDIR`.

## Integration Points

The file integrates into the CMake `XcodeProject-Device` `RunCMake` regression suite rather than standing alone. It contributes one scenario node in the suite: the driver configures it, optional build steps execute it, and a companion output or check file validates the result.

## Risks

These tests are sensitive to generator-specific behavior, so seemingly small changes in emitted paths, project structure, policy defaults, or diagnostic wording can invalidate them. Install-layout checks can fail on path normalization, configuration mismatch, or packaging changes even when the underlying build still succeeds. The directory-level coupling is high: renaming, moving, or changing nearby paired files without updating the harness will usually break the case.

## Test and Build Signals

Build and test signals are indirect: successful configure/generate, optional successful build or install, and successful comparison against companion `-check.cmake` or `-stdout/-stderr/-result` fixtures.
