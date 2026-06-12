# Research: sources/cmake/Tests/RunCMake/CMP0118/GenInSubdir-WARN.cmake

## Purpose
Thin policy-mode wrapper for the `GenInSubdir-WARN` RunCMake case. It exists to select unspecified and then delegate the real scenario logic to a shared fixture.

## Important APIs/Data Structures
Important commands: `include`. Included shared fixture(s): `GenInSubdir-Common.cmake`.
Policy markers visible in this file: None declared in this file.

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
The associated result is observed through sibling output files and the included common fixture; preview: `include(GenInSubdir-Common.cmake)`.
Listed source size: 35 bytes.
