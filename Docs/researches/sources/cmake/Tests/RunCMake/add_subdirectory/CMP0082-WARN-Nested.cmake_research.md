# Research: sources/cmake/Tests/RunCMake/add_subdirectory/CMP0082-WARN-Nested.cmake

## Purpose

This CMake script defines a test scenario within the `add_subdirectory` `RunCMake` suite. It encodes one focused configuration, policy, or generator behavior so the harness can verify CMake's handling of that case using a small, isolated project description.

## Important APIs and Data Structures

Primary CMake commands/macros used here are `add_subdirectory`, `install`, `message`.

## Control Flow

Install rules are attached where the scenario needs to validate generated installation scripts or deployed bundle layout. When CMake configures the directory, the resulting target graph or generated metadata becomes the observable output consumed by companion `-check.cmake` or `-stdout/-stderr/-result` files.

## Dependencies

Installation-oriented scenarios depend on CMake's install script generation and on predictable layout under the configured install prefix or `DESTDIR`. The file is also coupled to sibling fixtures in `sources/cmake/Tests/RunCMake/add_subdirectory`, notably `CMP0082-WARN-Nested-install-component-stdout.txt`, `CMP0082-WARN-Nested-install-stdout.txt`, `CMP0082-WARN-Nested-stderr.txt`, `CMP0082-WARN-NestedSub-install-component-stdout.txt`, `CMP0082-WARN-NestedSub-install-stdout.txt`.

## Integration Points

The file integrates into the CMake `add_subdirectory` `RunCMake` regression suite rather than standing alone. It contributes one scenario node in the suite: the driver configures it, optional build steps execute it, and a companion output or check file validates the result. Related listed files in the same directory include `CMP0082-WARN-Nested-install-component-stdout.txt`, `CMP0082-WARN-Nested-install-stdout.txt`, `CMP0082-WARN-Nested-stderr.txt`, `CMP0082-WARN-NestedSub-install-component-stdout.txt`, `CMP0082-WARN-NestedSub-install-stdout.txt`, which form the immediate local context for this integration.

## Risks

These tests are sensitive to generator-specific behavior, so seemingly small changes in emitted paths, project structure, policy defaults, or diagnostic wording can invalidate them. Install-layout checks can fail on path normalization, configuration mismatch, or packaging changes even when the underlying build still succeeds. The directory-level coupling is high: renaming, moving, or changing nearby paired files without updating the harness will usually break the case.

## Test and Build Signals

Build and test signals are indirect: successful configure/generate, optional successful build or install, and successful comparison against companion `-check.cmake` or `-stdout/-stderr/-result` fixtures. Companion verification artifacts in the same directory include `CMP0082-WARN-Nested-install-component-stdout.txt`, `CMP0082-WARN-Nested-install-stdout.txt`, `CMP0082-WARN-Nested-stderr.txt`, `CMP0082-WARN-NestedSub-install-component-stdout.txt`.
