# Research: sources/cmake/Tests/FindJNI/Minimal/MinimalVar.java

## Purpose
This file defines a compact Java-side fixture class used by the JNI lookup and invocation tests; is consumed from the nearby build script `sources/cmake/Tests/FindJNI/Minimal/CMakeLists.txt`.

## Important APIs/Data Structures
- Named types or classes: MinimalVar.
- Key functions or entry points: main.

## Control Flow
- There is little dynamic control flow here; the class primarily exposes fields or methods that the native/JNI side reflects on or calls.

## Dependencies
- Nearby companion files in the same test fixture include: CMakeLists.txt, MinimalTgt.java, minimal.cxx.
- Build integration is described by `sources/cmake/Tests/FindJNI/Minimal/CMakeLists.txt`.
- Compilation depends on a JDK toolchain consistent with the headers/libraries discovered on the native side.

## Integration Points
- It is part of a leaf test fixture whose exit code or successful compilation becomes the regression signal.

## Risks
- JNI fixtures are sensitive to JDK layout, classpath naming, and native signature mismatches across vendors/platforms.

## Test/Build Signals
- Build success is mediated by the nearby CMake script `sources/cmake/Tests/FindJNI/Minimal/CMakeLists.txt`.
- The file mainly contributes compile-time and reflection/class-loading signals rather than standalone runtime output.
