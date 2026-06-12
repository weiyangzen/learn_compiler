# Research: sources/cmake/Tests/CSharpLinkFromCxx/UsefulManagedCppClass.hpp

## Purpose
defines the managed C++ class exported by the `CSharpLinkFromCxx` fixture so native C++ can consume a managed binary.

## Important APIs/Data Structures
- `System` is part of the public type surface defined by this header.
- `CSharpLibrary` is part of the public type surface defined by this header.
- `UsefulManagedCppClass` is part of the public type surface defined by this header.

## Control Flow
- This file is compile-focused and keeps runtime logic minimal, letting the build outcome carry most of the signal.

## Dependencies
- Compiled in a directory that also contains related fixture files such as `.gitattributes`, `CMakeLists.txt`, `CSharpLinkFromCxx.cs`, `UsefulCSharpClass.cs`, `UsefulManagedCppClass.cpp`.
- Depends on the .NET/CLI runtime support provided by the MSVC toolchain.

## Integration Points
- It integrates with mixed-language target graphs where CMake must choose the right compile flags, references, and link language across C# and C++.

## Risks
- Risk is mostly around test fragility: the file is small, but its meaning depends heavily on how the surrounding fixture compiles or runs it.

## Test/Build Signals
- Successful compilation and linkage are the primary signals; many of these fixture files are never meant to contain rich runtime behavior.

