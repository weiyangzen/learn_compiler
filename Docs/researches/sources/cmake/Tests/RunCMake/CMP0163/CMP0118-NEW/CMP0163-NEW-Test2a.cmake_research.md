# Research: sources/cmake/Tests/RunCMake/CMP0163/CMP0118-NEW/CMP0163-NEW-Test2a.cmake

## Purpose
Thin policy-mode wrapper for the `CMP0163-NEW-Test2a` RunCMake case. It exists to select CMP0118=NEW and then delegate the real scenario logic to a shared fixture.

## Important APIs/Data Structures
Important commands: `cmake_policy, cmake_path, include`. Included shared fixture(s): `${CMAKE_CURRENT_LIST_DIR}/../Test-with-CMP0163-NEW.cmake`.
Policy markers visible in this file: CMP0118, CMP0163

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
The associated result is observed through sibling output files and the included common fixture; preview: `cmake_policy(SET CMP0118 NEW) | cmake_path(GET CMAKE_CURRENT_LIST_FILE STEM CMP0163_TESTCASE) | include(${CMAKE_CURRENT_LIST_DIR}/../Test-with-CMP0163-NEW.cmake)`.
Listed source size: 158 bytes.
