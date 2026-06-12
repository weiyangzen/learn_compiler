# Research: sources/cmake/Tests/CMakeCommands/target_compile_features/restrict_user.c

## Purpose
This source/header is a probe for compile-feature propagation, using language constructs like `auto` or `restrict` that only compile when the requested features are enabled.

## Important APIs/Data Structures
Parsed functions include `bar()`, `main()`. Included headers/modules are `lib_restrict.h`. Representative literals are `lib_restrict.h`.

## Control Flow
Control flow is minimal and usually linear: initialize test-visible state, call a small helper or return a fixed value, and rely on the surrounding CMake target wiring to make that behavior meaningful.

## Dependencies
Local dependencies from the listed subset include `CMakeLists.txt`, `lib_auto_type.cpp`, `lib_auto_type.h`, `lib_restrict.c`, `lib_restrict.h`, `lib_user.cpp`, `main.c`, `main.cpp`. External dependencies are mostly the standard library, compiler runtime, or Qt/CMake-generated headers referenced in the includes.

## Integration Points
Integration points are the CMake targets in the same test directory, generated headers or compile definitions injected by those targets, and any sibling libraries/executables that link against this file.

## Risks
Risk is mostly in the test contract rather than the implementation: if a helper becomes too smart, if signatures drift away from what the CMakeLists expects, or if platform-specific decoration changes, the test may stop isolating the intended behavior.

## Test/Build Signals
Test/build signals come from whether the file compiles, links, and produces the expected symbols or runtime return path inside its enclosing CMake test. Failures here usually indicate broken propagation of include paths, features, definitions, generated files, or link interfaces rather than complex logic bugs.
