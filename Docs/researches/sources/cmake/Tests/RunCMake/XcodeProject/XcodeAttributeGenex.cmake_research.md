# Research: sources/cmake/Tests/RunCMake/XcodeProject/XcodeAttributeGenex.cmake

## Purpose

This CMake script defines a test scenario within the `XcodeProject` `RunCMake` suite. It encodes one focused configuration, policy, or generator behavior so the harness can verify CMake's handling of that case using a small, isolated project description.

## Important APIs and Data Structures

Primary CMake commands/macros used here are `enable_language`, `add_executable`, `set_target_properties`, `set`. Named targets or case identifiers exposed by the file include `some`, `another`.

## Control Flow

The script begins by establishing policy or language context required by the scenario. It then declares the minimal targets, commands, or properties needed to exercise the behavior under test. When CMake configures the directory, the resulting target graph or generated metadata becomes the observable output consumed by companion `-check.cmake` or `-stdout/-stderr/-result` files.

## Dependencies

The file is also coupled to sibling fixtures in `sources/cmake/Tests/RunCMake/XcodeProject`, notably `XcodeAttributeGenex-check.cmake`, `XcodeAttributeGenexError-result.txt`, `XcodeAttributeGenexError-stderr.txt`, `XcodeAttributeGenexError.cmake`.

## Integration Points

The file integrates into the CMake `XcodeProject` `RunCMake` regression suite rather than standing alone. It contributes one scenario node in the suite: the driver configures it, optional build steps execute it, and a companion output or check file validates the result. Related listed files in the same directory include `XcodeAttributeGenex-check.cmake`, `XcodeAttributeGenexError-result.txt`, `XcodeAttributeGenexError-stderr.txt`, `XcodeAttributeGenexError.cmake`, which form the immediate local context for this integration.

## Risks

These tests are sensitive to generator-specific behavior, so seemingly small changes in emitted paths, project structure, policy defaults, or diagnostic wording can invalidate them. The directory-level coupling is high: renaming, moving, or changing nearby paired files without updating the harness will usually break the case.

## Test and Build Signals

Build and test signals are indirect: successful configure/generate, optional successful build or install, and successful comparison against companion `-check.cmake` or `-stdout/-stderr/-result` fixtures. Companion verification artifacts in the same directory include `XcodeAttributeGenex-check.cmake`, `XcodeAttributeGenexError-result.txt`, `XcodeAttributeGenexError-stderr.txt`, `XcodeAttributeGenexError.cmake`.
