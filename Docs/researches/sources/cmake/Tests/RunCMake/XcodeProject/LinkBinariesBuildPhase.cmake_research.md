# Research: sources/cmake/Tests/RunCMake/XcodeProject/LinkBinariesBuildPhase.cmake

## Purpose

This CMake script defines a test scenario within the `XcodeProject` `RunCMake` suite. It encodes one focused configuration, policy, or generator behavior so the harness can verify CMake's handling of that case using a small, isolated project description.

## Important APIs and Data Structures

Primary CMake commands/macros used here are `enable_language`, `set`, `func1`, `func2`, `func3`, `func4`, `func5`, `func6`, `func7`, `printf`. Named targets or case identifiers exposed by the file include `app1`, `app2`, `app3`, `staticFrameworkExt`, `sharedFrameworkExt`, `static1`, `shared1`, `shared3`.

## Control Flow

The script begins by establishing policy or language context required by the scenario. It then declares the minimal targets, commands, or properties needed to exercise the behavior under test. Conditional branches and small helper functions keep the scenario aligned with platform- or generator-specific expectations while reusing repeated setup. When CMake configures the directory, the resulting target graph or generated metadata becomes the observable output consumed by companion `-check.cmake` or `-stdout/-stderr/-result` files.

## Dependencies

The file is also coupled to sibling fixtures in `sources/cmake/Tests/RunCMake/XcodeProject`, notably `LinkBinariesBuildPhase_BUILT_ONLY-check.cmake`, `LinkBinariesBuildPhase_BUILT_ONLY.cmake`, `LinkBinariesBuildPhase_Funcs.cmake`, `LinkBinariesBuildPhase_INVALID-result.txt`, `LinkBinariesBuildPhase_INVALID-stderr.txt`.

## Integration Points

The file integrates into the CMake `XcodeProject` `RunCMake` regression suite rather than standing alone. It contributes one scenario node in the suite: the driver configures it, optional build steps execute it, and a companion output or check file validates the result. Related listed files in the same directory include `LinkBinariesBuildPhase_BUILT_ONLY-check.cmake`, `LinkBinariesBuildPhase_BUILT_ONLY.cmake`, `LinkBinariesBuildPhase_Funcs.cmake`, `LinkBinariesBuildPhase_INVALID-result.txt`, `LinkBinariesBuildPhase_INVALID-stderr.txt`, which form the immediate local context for this integration.

## Risks

These tests are sensitive to generator-specific behavior, so seemingly small changes in emitted paths, project structure, policy defaults, or diagnostic wording can invalidate them. The directory-level coupling is high: renaming, moving, or changing nearby paired files without updating the harness will usually break the case.

## Test and Build Signals

Build and test signals are indirect: successful configure/generate, optional successful build or install, and successful comparison against companion `-check.cmake` or `-stdout/-stderr/-result` fixtures. Companion verification artifacts in the same directory include `LinkBinariesBuildPhase_BUILT_ONLY-check.cmake`, `LinkBinariesBuildPhase_BUILT_ONLY.cmake`, `LinkBinariesBuildPhase_Funcs.cmake`, `LinkBinariesBuildPhase_INVALID-result.txt`.
