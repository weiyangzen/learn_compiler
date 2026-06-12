# Research: sources/cmake/Tests/ComplexOneConfig/Executable/complex_nobuild.cxx

## Purpose
This file belongs to the one-config Complex executable fixture covering generated headers, compile flags, build events, and EXCLUDE_FROM_ALL behavior and serves as a sentinel or generated-input artifact in the surrounding test. It intentionally hard-fails compilation if the file is built in the wrong target path.

## Important APIs/data structures
- The file relies on simple file-local logic rather than a rich public API surface.

## Control flow
- The file has no executable logic; its role is determined by how surrounding build rules consume it.

## Dependencies
- Depends mainly on the sibling target wiring described by the local `CMakeLists.txt`.

## Integration points
- Referenced by listed peers such as `sources/cmake/Tests/ComplexOneConfig/Executable/CMakeLists.txt`.
- Shares its directory with `A.cxx`, `A.h`, `A.hh`, `A.txt`, `CMakeLists.txt`, which together define the fixture behavior.

## Risks
- Compilation is expected to fail if the build graph mistakenly treats this file as a normal build input.

## Test/build signals
- Contains explicit `#error` guards that convert an incorrect build decision into a compile-time failure.
