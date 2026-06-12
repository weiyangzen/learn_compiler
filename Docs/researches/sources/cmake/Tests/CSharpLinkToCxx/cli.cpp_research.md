# Research: sources/cmake/Tests/CSharpLinkToCxx/cli.cpp

## Purpose
implements the managed C++ bridge methods exposed to the C# executable in the mixed-language linking test.

## Important APIs/Data Structures
- Include dependency `cli.hpp` shapes the compile-time contract for this translation unit.
- `MyCli::testMyCli()` is one of the concrete functions or methods implemented or declared here.

## Control Flow
- `testMyCli()` contains the file’s primary behavior and is called either by the test harness or by neighboring fixture code.

## Dependencies
- Builds against `cli.hpp`.
- Compiled in a directory that also contains related fixture files such as `CMakeLists.txt`, `cli.hpp`, `cpp_native.cpp`, `cpp_native.hpp`, `cpp_static.cpp`.
- Depends on the .NET/CLI runtime support provided by the MSVC toolchain.

## Integration Points
- It integrates with mixed-language target graphs where CMake must choose the right compile flags, references, and link language across C# and C++.

## Risks
- Risk is mostly around test fragility: the file is small, but its meaning depends heavily on how the surrounding fixture compiles or runs it.

## Test/Build Signals
- Successful compilation and linkage are the primary signals; many of these fixture files are never meant to contain rich runtime behavior.

