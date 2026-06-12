# Research: sources/cmake/Tests/JavaJavah/B.java

File profile: Java source fixture; 19 lines / 305 characters.
Suite context: `JavaJavah`. Legacy javah/native-interface generation coverage.

## Purpose
This source supports the `JavaJavah` fixture by defining symbols such as `B, printName, loadLibrary, println`. The implementation is intentionally small so the test isolates build-graph or toolchain behavior instead of business logic.

## Important APIs/Data Structures
Declared classes: `B` Methods in play: `B, printName, loadLibrary, println, exit`

## Control Flow
Execution is lightweight and purpose-built for the surrounding test: the file exposes only the minimal control flow needed to compile, link, parse, or validate a specific behavior.

## Dependencies
The class depends mostly on the enclosing Java/CMake build wiring rather than on an extensive API surface.

## Integration Points
`sources/cmake/Tests/JavaJavah/B.java` integrates as a fixture source within the `JavaJavah` test tree, giving the surrounding `CMakeLists.txt` files concrete compilation, linkage, or runtime inputs.

## Risks
Legacy tooling coverage can age badly as JDKs deprecate or replace historical native-header workflows.

## Test/Build Signals
Build/test signals are small and concrete: the file acts as a compile/link fixture for the enclosing test.
