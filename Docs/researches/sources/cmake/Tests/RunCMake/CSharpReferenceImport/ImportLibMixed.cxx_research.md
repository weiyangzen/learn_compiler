# Research: sources/cmake/Tests/RunCMake/CSharpReferenceImport/ImportLibMixed.cxx

File profile: C-family source fixture; 8 lines / 136 characters.
Suite context: `CSharpReferenceImport`. RunCMake coverage for importing native, managed, and mixed C++/CLI reference libraries into C#-related builds.

## Purpose
This source file defines a managed or mixed-language fixture used to exercise C# and C++/CLI reference import behavior.

## Important APIs/Data Structures
Defined entry points or helpers: `Message()`. The managed `ref class` declaration is the main API surface exposed to the test harness.

## Control Flow
The control flow is intentionally small and deterministic so the surrounding build-system test isolates one compiler or linker behavior.

## Dependencies
The source also depends on the managed .NET runtime and C++/CLI support.

## Integration Points
It integrates as a build fixture in the surrounding RunCMake project. CMake targets compile or link it, and later steps package or inspect the resulting binaries.

## Risks
Managed or mixed-language fixtures depend on compiler-specific support that is not uniformly available across generators.

## Test/Build Signals
The signal is primarily compile/link success under the tested language mode, runtime, or import-library configuration.
