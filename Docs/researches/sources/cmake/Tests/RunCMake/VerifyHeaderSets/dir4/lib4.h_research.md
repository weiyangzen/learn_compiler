# Research: sources/cmake/Tests/RunCMake/VerifyHeaderSets/dir4/lib4.h

## Purpose
This source fixture supports the `dir4` test area by providing a minimal compile-time or runtime input for generated projects and build-system checks.

## Important APIs/Data Structures
Defined symbols/data markers: lib4. Additional notable tokens: none.

## Control Flow
Control flow is intentionally minimal so the surrounding CMake test can isolate generator, header-verification, source-group, or SDK behavior rather than application logic.

## Dependencies
Nearest harness: `sources/cmake/Tests/RunCMake/VerifyHeaderSets/RunCMakeTest.cmake`

## Integration Points
It is consumed by one or more local CMake scenarios as a stable, low-noise input file whose exact name or language matters to the generated project layout.

## Risks
Because the fixture is intentionally tiny, accidental edits can remove the exact shape needed to trigger the surrounding generator, policy, or header-verification behavior.

## Test/Build Signals
Symbols seen: lib4 File snapshot: #ifdef _WIN32 __declspec(dllimport) #endif extern void lib4(void);
