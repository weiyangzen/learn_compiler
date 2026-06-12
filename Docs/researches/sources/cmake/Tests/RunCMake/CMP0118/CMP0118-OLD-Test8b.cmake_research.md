# Research: sources/cmake/Tests/RunCMake/CMP0118/CMP0118-OLD-Test8b.cmake

## Purpose
Thin policy-mode wrapper for the `CMP0118-OLD-Test8b` RunCMake case. It exists to select CMP0118=OLD and then delegate the real scenario logic to a shared fixture.

## Important APIs/Data Structures
Important commands: `cmake_policy, include`. Included shared fixture(s): `CMP0118-Common-Test8b.cmake`.
Policy markers visible in this file: CMP0118

## Control Flow
Execution is linear: optionally set the policy or warning knob, then `include(...)` the common scenario file so the same underlying test can be exercised under a different policy state.

## Dependencies
Depends directly on the included common case file and indirectly on the directory `CMakeLists.txt` that selects this wrapper.
Same-stem sibling artifacts in the listed batch: No same-stem sibling artifacts.

## Integration Points
Integrates policy selection with sibling golden files ``.

## Risks
Even though the file is small, an incorrect include target or policy mode would invalidate the entire policy comparison for that case.

## Test/Build Signals
The associated result is observed through sibling output files and the included common fixture; preview: `cmake_policy(SET CMP0118 OLD) | include(CMP0118-Common-Test8b.cmake)`.
Listed source size: 67 bytes.
