# Research: sources/cmake/Tests/RunCMake/CSharpReferenceImport/ImportLibMixedNative.h

File profile: C-family header fixture; 13 lines / 214 characters.
Suite context: `CSharpReferenceImport`. RunCMake coverage for importing native, managed, and mixed C++/CLI reference libraries into C#-related builds.

## Purpose
This header supports the nearby C++ fixture sources, usually by exposing declarations needed to compile the reference-import or mixed-language test case.

## Important APIs/Data Structures
Header-level APIs are the exported declarations and macros.

## Control Flow
The file is consumed sequentially by the surrounding verifier, which interprets each line as expected output, menu text, license text, or package metadata.

## Dependencies
This fixture depends on the enclosing `CSharpReferenceImport` scenario to load it at the correct step; by itself it has no executable dependency graph.

## Integration Points
It integrates as a build fixture in the surrounding RunCMake project. CMake targets compile or link it, and later steps package or inspect the resulting binaries.

## Risks
The main risk is fixture drift: these files encode narrow expectations that must evolve alongside the tested generator behavior.

## Test/Build Signals
The file contributes fixture data, so its signal is whether the `CSharpReferenceImport` test consumes it successfully.
