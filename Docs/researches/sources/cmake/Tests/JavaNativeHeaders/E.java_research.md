# Research: sources/cmake/Tests/JavaNativeHeaders/E.java

File profile: Java source fixture; 19 lines / 305 characters.
Suite context: `JavaNativeHeaders`. Native-header generation coverage for Java targets.

## Purpose
This source supports the `JavaNativeHeaders` fixture by defining symbols such as `E, printName, loadLibrary, println`. The implementation is intentionally small so the test isolates build-graph or toolchain behavior instead of business logic.

## Important APIs/Data Structures
Declared classes: `E` Methods in play: `E, printName, loadLibrary, println, exit`

## Control Flow
Execution is lightweight and purpose-built for the surrounding test: the file exposes only the minimal control flow needed to compile, link, parse, or validate a specific behavior.

## Dependencies
The class depends mostly on the enclosing Java/CMake build wiring rather than on an extensive API surface.

## Integration Points
`sources/cmake/Tests/JavaNativeHeaders/E.java` integrates as a fixture source within the `JavaNativeHeaders` test tree, giving the surrounding `CMakeLists.txt` files concrete compilation, linkage, or runtime inputs.

## Risks
Generated header names and placement are toolchain-sensitive and easy to regress across JDK versions.

## Test/Build Signals
Build/test signals are small and concrete: the file acts as a compile/link fixture for the enclosing test.
