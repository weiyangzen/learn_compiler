# Research: sources/cmake/Tests/CSharpLinkToCxx/cpp_native.hpp

## Purpose
defines the unmanaged C++ side library referenced by the C# link test to validate warning and reference handling.

## Important APIs/Data Structures
- `CppApp` is part of the public type surface defined by this header.
- `MyCpp` is part of the public type surface defined by this header.

## Control Flow
- This file is compile-focused and keeps runtime logic minimal, letting the build outcome carry most of the signal.

## Dependencies
- Compiled in a directory that also contains related fixture files such as `CMakeLists.txt`, `cli.cpp`, `cli.hpp`, `cpp_native.cpp`, `cpp_static.cpp`.

## Integration Points
- It integrates with mixed-language target graphs where CMake must choose the right compile flags, references, and link language across C# and C++.

## Risks
- Risk is mostly around test fragility: the file is small, but its meaning depends heavily on how the surrounding fixture compiles or runs it.

## Test/Build Signals
- Successful compilation and linkage are the primary signals; many of these fixture files are never meant to contain rich runtime behavior.

