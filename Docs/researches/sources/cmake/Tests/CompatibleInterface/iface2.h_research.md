# Research: sources/cmake/Tests/CompatibleInterface/iface2.h

## Purpose
provides code for the compatible-interface fixture so property-driven compile definitions can be checked against actual compilation.

## Important APIs/Data Structures
- Include dependency `iface2_export.h` shapes the compile-time contract for this translation unit.
- `IFACE2_EXPORT` is part of the public type surface defined by this header.

## Control Flow
- This file is compile-focused and keeps runtime logic minimal, letting the build outcome carry most of the signal.

## Dependencies
- Builds against `iface2_export.h`.
- Compiled in a directory that also contains related fixture files such as `CMakeLists.txt`, `bar.cpp`, `empty.cpp`, `foo.cpp`, `iface2.cpp`.

## Integration Points
- It integrates with target-property propagation checks where compile definitions are synthesized from transitive interface properties.

## Risks
- Risk is mostly around test fragility: the file is small, but its meaning depends heavily on how the surrounding fixture compiles or runs it.

## Test/Build Signals
- Successful compilation and linkage are the primary signals; many of these fixture files are never meant to contain rich runtime behavior.

