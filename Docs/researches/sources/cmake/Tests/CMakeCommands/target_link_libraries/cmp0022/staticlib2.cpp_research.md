# Research: sources/cmake/Tests/CMakeCommands/target_link_libraries/cmp0022/staticlib2.cpp

## Purpose
This file is a dependency or consumer used to make link-interface behavior, policy handling, or transitive usage requirements observable.

## Important APIs/Data Structures
Parsed functions include `staticlib2()`. Representative literals are `STATICLIB2_IFACE_1 incorrectly not defined`, `STATICLIB2_IFACE_2 incorrectly not defined`.

## Control Flow
Control flow is minimal and usually linear: initialize test-visible state, call a small helper or return a fixed value, and rely on the surrounding CMake target wiring to make that behavior meaningful.

## Dependencies
Local dependencies from the listed subset include `CMakeLists.txt`, `cmp0022exe.cpp`, `cmp0022ifacelib.cpp`, `cmp0022ifacelib.h`, `cmp0022lib.cpp`, `cmp0022lib.h`, `onlyplainlib1.cpp`, `onlyplainlib1.h`, `onlyplainlib2.cpp`, `onlyplainlib2.h`. External dependencies are mostly the standard library, compiler runtime, or Qt/CMake-generated headers referenced in the includes.

## Integration Points
Integration points are the CMake targets in the same test directory, generated headers or compile definitions injected by those targets, and any sibling libraries/executables that link against this file.

## Risks
Risk is mostly in the test contract rather than the implementation: if a helper becomes too smart, if signatures drift away from what the CMakeLists expects, or if platform-specific decoration changes, the test may stop isolating the intended behavior.

## Test/Build Signals
Test/build signals come from whether the file compiles, links, and produces the expected symbols or runtime return path inside its enclosing CMake test. Failures here usually indicate broken propagation of include paths, features, definitions, generated files, or link interfaces rather than complex logic bugs.
