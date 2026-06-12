# Research: sources/cmake/Tests/CSharpLinkToCxx/cpp_native.cpp

## Purpose
defines the unmanaged C++ side library referenced by the C# link test to validate warning and reference handling.

## Important APIs/Data Structures
- Include dependency `cpp_native.hpp` shapes the compile-time contract for this translation unit.
- Include dependency `iostream` shapes the compile-time contract for this translation unit.
- `MyCpp::testMyCpp()` is one of the concrete functions or methods implemented or declared here.

## Control Flow
- `testMyCpp()` contains the file’s primary behavior and is called either by the test harness or by neighboring fixture code.
- The runtime path stays intentionally small so failures map back to build-system behavior rather than application complexity.

## Dependencies
- Builds against `cpp_native.hpp`.
- Builds against `iostream`.
- Compiled in a directory that also contains related fixture files such as `CMakeLists.txt`, `cli.cpp`, `cli.hpp`, `cpp_native.hpp`, `cpp_static.cpp`.

## Integration Points
- It integrates with mixed-language target graphs where CMake must choose the right compile flags, references, and link language across C# and C++.

## Risks
- Risk is mostly around test fragility: the file is small, but its meaning depends heavily on how the surrounding fixture compiles or runs it.

## Test/Build Signals
- Successful compilation and linkage are the primary signals; many of these fixture files are never meant to contain rich runtime behavior.

