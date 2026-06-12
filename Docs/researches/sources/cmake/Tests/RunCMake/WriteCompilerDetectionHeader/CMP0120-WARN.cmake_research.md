# Research: sources/cmake/Tests/RunCMake/WriteCompilerDetectionHeader/CMP0120-WARN.cmake

## Purpose
Policy regression scenario for CMP0120 in `WARN` mode using the default directory entry point.

## Important APIs/Data Structures
Uses `cmake_policy(SET CMP0120 ...)` when applicable and `include(WriteCompilerDetectionHeader)`. The important contract is whether including the removed module warns, errors, or succeeds under the chosen policy state.

## Control Flow
The scenario is intentionally tiny: set the policy state if needed, then include the module. The interesting behavior happens inside CMake policy handling and module load-time diagnostics.

## Dependencies
Depends on policy CMP0120 and the presence/removal semantics of the legacy `WriteCompilerDetectionHeader` module.

## Integration Points
Executed by `RunCMakeTest.cmake` and compared against a sibling expected stderr/result fixture when one is present.

## Risks
Highly coupled to exact policy transition behavior and warning wording.

## Test/Build Signals
The expected signal is the CMP0120 `WARN` behavior: warnings in WARN mode, legacy behavior in OLD mode, or hard failure/removal semantics in NEW mode, depending on the matching fixture.
