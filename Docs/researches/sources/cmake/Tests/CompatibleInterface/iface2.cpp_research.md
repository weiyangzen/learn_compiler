# Research: sources/cmake/Tests/CompatibleInterface/iface2.cpp

## Purpose
provides code for the compatible-interface fixture so property-driven compile definitions can be checked against actual compilation.

## Important APIs/Data Structures
- Include dependency `iface2.h` shapes the compile-time contract for this translation unit.
- `Iface2::foo()` is one of the concrete functions or methods implemented or declared here.

## Control Flow
- `foo()` contains the file’s primary behavior and is called either by the test harness or by neighboring fixture code.
- The runtime path stays intentionally small so failures map back to build-system behavior rather than application complexity.

## Dependencies
- Builds against `iface2.h`.
- Compiled in a directory that also contains related fixture files such as `CMakeLists.txt`, `bar.cpp`, `empty.cpp`, `foo.cpp`, `iface2.h`.

## Integration Points
- It integrates with target-property propagation checks where compile definitions are synthesized from transitive interface properties.

## Risks
- Risk is mostly around test fragility: the file is small, but its meaning depends heavily on how the surrounding fixture compiles or runs it.

## Test/Build Signals
- Successful compilation and linkage are the primary signals; many of these fixture files are never meant to contain rich runtime behavior.

