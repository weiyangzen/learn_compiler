# Research: sources/cmake/Tests/JavaNativeHeaders/HelloWorld3.java

File profile: Java source fixture; 15 lines / 237 characters.
Suite context: `JavaNativeHeaders`. Native-header generation coverage for Java targets.

## Purpose
This translation unit provides a small executable endpoint for the `JavaNativeHeaders` suite. Its job is usually to compile and link under a particular set of target properties so the build system can validate configuration behavior.

## Important APIs/Data Structures
Declared classes: `HelloWorld3` Methods in play: `main, D, printName, E, println`

## Control Flow
Control flow is intentionally short: the file exists to compile, link, or emit a small runtime signal that the surrounding CMake test can validate.

## Dependencies
The class depends mostly on the enclosing Java/CMake build wiring rather than on an extensive API surface.

## Integration Points
`sources/cmake/Tests/JavaNativeHeaders/HelloWorld3.java` integrates as a fixture source within the `JavaNativeHeaders` test tree, giving the surrounding `CMakeLists.txt` files concrete compilation, linkage, or runtime inputs.

## Risks
Generated header names and placement are toolchain-sensitive and easy to regress across JDK versions.

## Test/Build Signals
Build/test signals are small and concrete: the file compiles into an executable entry point.
