# Research: sources/cmake/Tests/CSharpLinkToCxx/cli.hpp

## Purpose
declares the managed C++ bridge type that the C# executable links against in the mixed-language fixture.

## Important APIs/Data Structures
- `CLIApp` is part of the public type surface defined by this header.
- `MyCli` is part of the public type surface defined by this header.

## Control Flow
- This file is compile-focused and keeps runtime logic minimal, letting the build outcome carry most of the signal.

## Dependencies
- Compiled in a directory that also contains related fixture files such as `CMakeLists.txt`, `cli.cpp`, `cpp_native.cpp`, `cpp_native.hpp`, `cpp_static.cpp`.

## Integration Points
- It integrates with mixed-language target graphs where CMake must choose the right compile flags, references, and link language across C# and C++.

## Risks
- Risk is mostly around test fragility: the file is small, but its meaning depends heavily on how the surrounding fixture compiles or runs it.

## Test/Build Signals
- Successful compilation and linkage are the primary signals; many of these fixture files are never meant to contain rich runtime behavior.

