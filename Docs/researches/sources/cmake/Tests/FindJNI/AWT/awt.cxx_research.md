# Research: sources/cmake/Tests/FindJNI/AWT/awt.cxx

## Purpose
This file implements native JNI bridge functions used by the surrounding Java/C++ integration test; is compiled or consumed by targets such as AWTTgt, AWTVar.

## Important APIs/Data Structures
- Headers or APIs pulled in: jawt.h.
- Exercises JNI handle types (`JNIEnv`, `JavaVM`, related signatures) to validate the located JDK headers and libraries.

## Control Flow
- Control flow is straightforward and file-local, with behavior driven by the surrounding test harness rather than internal abstraction layers.

## Dependencies
- Direct source-level dependencies: jawt.h.
- Nearby companion files in the same test fixture include: AWTTgt.java, AWTVar.java, CMakeLists.txt.
- Build integration is described by `sources/cmake/Tests/FindJNI/AWT/CMakeLists.txt`.

## Integration Points
- The file is wired into CMake targets: AWTTgt, AWTVar.
- It is part of a leaf test fixture whose exit code or successful compilation becomes the regression signal.

## Risks
- JNI fixtures are sensitive to JDK layout, classpath naming, and native signature mismatches across vendors/platforms.

## Test/Build Signals
- Compilation signal comes from targets AWTTgt, AWTVar.
