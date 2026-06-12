# Research: sources/cmake/Tests/RunCMake/CMP0160/CMP0160-OLD.cmake

## Purpose
Thin policy-mode wrapper for the `CMP0160-OLD` RunCMake case. It exists to select CMP0160=OLD and then delegate the real scenario logic to a shared fixture.

## Important APIs/Data Structures
Important commands: `project, cmake_policy, include`. Included shared fixture(s): `${CMAKE_CURRENT_LIST_DIR}/READONLY_PROPERTIES.cmake`.
Policy markers visible in this file: CMP0160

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
The associated result is observed through sibling output files and the included common fixture; preview: `project(ReadOnly LANGUAGES NONE) | cmake_policy(SET CMP0160 OLD) | include(${CMAKE_CURRENT_LIST_DIR}/READONLY_PROPERTIES.cmake)`.
Listed source size: 125 bytes.
