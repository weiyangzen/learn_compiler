# Research: sources/cmake/Tests/RunCMake/Sbom/cmake/baz-config-version.cmake

## Purpose
Case-specific CMake script for the `Sbom` suite. It encodes one scenario that the RunCMake harness configures or executes to validate command semantics, policy behavior, generator output, or toolchain integration.

## Important APIs/Data Structures
- Key CMake commands: `set`, `if`, `else`, `endif`, `elseif`
- Notable variables/properties: `PACKAGE_VERSION`, `PACKAGE_FIND_VERSION_RANGE`, `VERSION_LESS`, `PACKAGE_FIND_VERSION_RANGE_MIN`, `PACKAGE_VERSION_COMPATIBLE`, `FALSE`, `PACKAGE_FIND_VERSION_RANGE_MAX`, `VERSION_GREATER`, `TRUE`, `PACKAGE_FIND_VERSION`, `VERSION_EQUAL`, `PACKAGE_VERSION_EXACT`

## Control Flow
- Execution is linear CMake script evaluation across 29 lines. The dominant steps are the commands `set`, `if`, `else`, `endif`, `elseif` and any side effects they trigger in configure/build/test phases.

## Dependencies
- It depends on built-in CMake commands and the shared RunCMake contract for expected file naming and per-case binary directories.

## Integration Points
- The primary integration point is the `Sbom` suite runner and the shared `RunCMake.cmake` harness semantics.
- Its outputs are consumed via conventional sidecar files (`-stderr.txt`, `-stdout.txt`, `-result.txt`, or `-check.cmake`) when those files exist for the same case stem.

## Risks
- This test style is brittle to diagnostic wording, generator-specific formatting, and platform/version drift because many assertions match exact output fragments or property values.
- Version- and policy-sensitive behavior can start failing when newer CMake defaults, compilers, or generators shift warnings or feature gates.

## Test/Build Signals
- Build/test signal: file type is `.cmake` with 29 lines and 27 non-empty lines; it participates at configure time unless explicitly executed as a post-build/post-install check.
