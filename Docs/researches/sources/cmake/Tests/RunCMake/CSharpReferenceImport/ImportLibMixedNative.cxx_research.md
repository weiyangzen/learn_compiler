# Research: sources/cmake/Tests/RunCMake/CSharpReferenceImport/ImportLibMixedNative.cxx

File profile: C-family source fixture; 8 lines / 149 characters.
Suite context: `CSharpReferenceImport`. RunCMake coverage for importing native, managed, and mixed C++/CLI reference libraries into C#-related builds.

## Purpose
This source file supplies a compile/link fixture for the surrounding RunCMake scenario, keeping the test focused on build-system semantics instead of application complexity.

## Important APIs/Data Structures
Included headers: `ImportLibMixedNative.h`, `iostream`.

## Control Flow
The control flow is intentionally small and deterministic so the surrounding build-system test isolates one compiler or linker behavior.

## Dependencies
Compile-time dependencies include `ImportLibMixedNative.h`, `iostream`.

## Integration Points
It integrates as a build fixture in the surrounding RunCMake project. CMake targets compile or link it, and later steps package or inspect the resulting binaries.

## Risks
The main risk is fixture drift: these files encode narrow expectations that must evolve alongside the tested generator behavior.

## Test/Build Signals
The signal is primarily compile/link success under the tested language mode, runtime, or import-library configuration.
