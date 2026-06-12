# Research: sources/cmake/Tests/RunCMake/cmake-E-bin2c/generate_binaries.cmake

## Purpose

This CMake script defines a test scenario within the `cmake-E-bin2c` `RunCMake` suite. It encodes one focused configuration, policy, or generator behavior so the harness can verify CMake's handling of that case using a small, isolated project description.

## Important APIs and Data Structures

Primary CMake commands/macros used here are `enable_language`, `include`, `function`, `file`, `if`, `message`, `endif`, `endfunction`, `verify_long_c`, `add_executable`. Named targets or case identifiers exposed by the file include `generate_binary`, `verify_long_variants`, `generate_very_long`, `verify_`, `verify_long_variants_contents`, `verify_very_long_hash`, `record_very_long`. The file defines helper functions `verify_long_c`, `generate_binary` to factor repeated setup or assertions across related cases.

## Control Flow

The script begins by establishing policy or language context required by the scenario. It then declares the minimal targets, commands, or properties needed to exercise the behavior under test. Conditional branches and small helper functions keep the scenario aligned with platform- or generator-specific expectations while reusing repeated setup. When CMake configures the directory, the resulting target graph or generated metadata becomes the observable output consumed by companion `-check.cmake` or `-stdout/-stderr/-result` files.

## Dependencies

Local includes such as `"${CMAKE_CURRENT_SOURCE_DIR}/hashes.cmake"`, `"${CMAKE_CURRENT_SOURCE_DIR}/very_long_params.cmake"` provide helper assertions or reusable scenario fragments.

## Integration Points

The file integrates into the CMake `cmake-E-bin2c` `RunCMake` regression suite rather than standing alone. It contributes one scenario node in the suite: the driver configures it, optional build steps execute it, and a companion output or check file validates the result.

## Risks

These tests are sensitive to generator-specific behavior, so seemingly small changes in emitted paths, project structure, policy defaults, or diagnostic wording can invalidate them. Because failure is often signaled by explicit CMake errors, any helper that misses an edge case may convert a diagnostic regression into an apparently unrelated hard failure. The directory-level coupling is high: renaming, moving, or changing nearby paired files without updating the harness will usually break the case.

## Test and Build Signals

Build and test signals are indirect: successful configure/generate, optional successful build or install, and successful comparison against companion `-check.cmake` or `-stdout/-stderr/-result` fixtures. This file specifically references `FATAL_ERROR`, which hints at the exact policy, platform, or harness features under observation.
