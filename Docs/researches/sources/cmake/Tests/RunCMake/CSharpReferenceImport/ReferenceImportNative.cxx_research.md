# Research: sources/cmake/Tests/RunCMake/CSharpReferenceImport/ReferenceImportNative.cxx

File profile: C-family source fixture; 13 lines / 240 characters.
Suite context: `CSharpReferenceImport`. RunCMake coverage for importing native, managed, and mixed C++/CLI reference libraries into C#-related builds.

## Purpose
This source file provides an executable fixture that the surrounding CMake test builds and then runs, packages, or interrogates to confirm toolchain behavior.

## Important APIs/Data Structures
Defined entry points or helpers: `main()`. Included headers: `ImportLibNative.h`, `ImportLibMixedNative.h`, `iostream`.

## Control Flow
Control flow starts in `main()` and stays linear, because the file's job is to provide a deterministic fixture for build or package tests.

## Dependencies
Compile-time dependencies include `ImportLibNative.h`, `ImportLibMixedNative.h`, `iostream`.

## Integration Points
It integrates as a build fixture in the surrounding RunCMake project. CMake targets compile or link it, and later steps package or inspect the resulting binaries.

## Risks
The main risk is fixture drift: these files encode narrow expectations that must evolve alongside the tested generator behavior.

## Test/Build Signals
The concrete signal is that the file compiles, links, and produces the runtime behavior expected by the enclosing scenario.
