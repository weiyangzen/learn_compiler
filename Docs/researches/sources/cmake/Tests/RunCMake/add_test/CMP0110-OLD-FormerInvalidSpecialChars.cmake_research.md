# Research: sources/cmake/Tests/RunCMake/add_test/CMP0110-OLD-FormerInvalidSpecialChars.cmake

## Purpose

This CMake script defines a test scenario within the `add_test` `RunCMake` suite. It encodes one focused configuration, policy, or generator behavior so the harness can verify CMake's handling of that case using a small, isolated project description.

## Important APIs and Data Structures

Primary CMake commands/macros used here are `cmake_policy`, `include`.

## Control Flow

The script begins by establishing policy or language context required by the scenario. When CMake configures the directory, the resulting target graph or generated metadata becomes the observable output consumed by companion `-check.cmake` or `-stdout/-stderr/-result` files.

## Dependencies

Local includes such as `CMP0110-Common-FormerInvalidSpecialChars.cmake` provide helper assertions or reusable scenario fragments. The file is also coupled to sibling fixtures in `sources/cmake/Tests/RunCMake/add_test`, notably `CMP0110-OLD-FormerInvalidSpecialChars-ctest-result.txt`, `CMP0110-OLD-FormerInvalidSpecialChars-ctest-stderr.txt`, `CMP0110-OLD-FormerInvalidSpecialChars-ctest-stdout.txt`, `CMP0110-OLD-FormerInvalidSpecialChars-stderr.txt`, `CMP0110-OLD-FormerInvalidSpecialCharsMC-ctest-result.txt`.

## Integration Points

The file integrates into the CMake `add_test` `RunCMake` regression suite rather than standing alone. It contributes one scenario node in the suite: the driver configures it, optional build steps execute it, and a companion output or check file validates the result. Related listed files in the same directory include `CMP0110-OLD-FormerInvalidSpecialChars-ctest-result.txt`, `CMP0110-OLD-FormerInvalidSpecialChars-ctest-stderr.txt`, `CMP0110-OLD-FormerInvalidSpecialChars-ctest-stdout.txt`, `CMP0110-OLD-FormerInvalidSpecialChars-stderr.txt`, `CMP0110-OLD-FormerInvalidSpecialCharsMC-ctest-result.txt`, which form the immediate local context for this integration.

## Risks

These tests are sensitive to generator-specific behavior, so seemingly small changes in emitted paths, project structure, policy defaults, or diagnostic wording can invalidate them. The directory-level coupling is high: renaming, moving, or changing nearby paired files without updating the harness will usually break the case.

## Test and Build Signals

Build and test signals are indirect: successful configure/generate, optional successful build or install, and successful comparison against companion `-check.cmake` or `-stdout/-stderr/-result` fixtures. Companion verification artifacts in the same directory include `CMP0110-OLD-FormerInvalidSpecialChars-ctest-result.txt`, `CMP0110-OLD-FormerInvalidSpecialChars-ctest-stderr.txt`, `CMP0110-OLD-FormerInvalidSpecialChars-ctest-stdout.txt`, `CMP0110-OLD-FormerInvalidSpecialChars-stderr.txt`.
