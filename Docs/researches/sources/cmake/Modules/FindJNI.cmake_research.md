# Research: sources/cmake/Modules/FindJNI.cmake

## Purpose
`FindJNI.cmake` discovers JNI headers and libraries across desktop JVMs, Apple framework layouts, Windows registry installations, and Android NDK toolchains. It also models optional components such as `AWT`, `JVM`, and Android `NativeHelper`, then exposes imported targets for each resolved piece.

## Important APIs/Data Structures
The main public variables are `JNI_FOUND`, `JNI_<component>_FOUND`, `JNI_INCLUDE_DIRS`, `JNI_LIBRARIES`, `JAVA_INCLUDE_PATH`, `JAVA_INCLUDE_PATH2`, `JAVA_AWT_LIBRARY`, `JAVA_JVM_LIBRARY`, and `JAVA_NativeHelper_LIBRARY`. The central helper is the `java_append_library_directories()` macro, which expands `{libarch}` placeholders using `CMAKE_SYSTEM_PROCESSOR` heuristics. Imported targets are `JNI::JNI`, `JNI::AWT`, `JNI::JVM`, and `JNI::NativeHelper`. On Android, `JNI_VERSION*` is derived from the NDK’s `source.properties`.

## Control Flow
The module starts by normalizing requested components. Desktop builds default to required `AWT` and `JVM`; Android API level 31+ defaults to `NativeHelper`, and a requested `JVM` implicitly pulls `NativeHelper`. It then loads `CMakeFindJavaCommon.cmake`, gathers search roots from `JAVA_HOME`, Windows registry keys, hard-coded Unix paths, and adjacent directories inferred from Java executables. Apple builds additionally switch between framework and non-framework searches, including an `xcodebuild -version` check to disable framework preference on newer Xcode releases. After library discovery, the module locates `jni.h`, probes whether `jni_md.h` is required by compiling a tiny source snippet, finds the secondary include directory if needed, and resolves optional `jawt.h`. Android builds also search `libnativehelper.so` and alias it as `JAVA_JVM_LIBRARY` when no real JVM library exists. Finally, `find_package_handle_standard_args()` evaluates required variables and components, and the module creates imported targets with carefully chosen interface edges to avoid duplicate-symbol issues when `NativeHelper` stands in for `JVM`.

## Dependencies
It depends on `CheckSourceCompiles`, `CMakePushCheckState`, `FindPackageHandleStandardArgs`, and `CMakeFindJavaCommon.cmake`. On Apple it may invoke `xcodebuild`; on Windows it reads registry keys; on Android it reads the NDK metadata file.

## Integration Points
This module is often paired with `FindJava`, but it can also infer locations independently from `JAVA_HOME`, registry data, and filesystem heuristics. The exported targets are the stable downstream interface and allow native code targets to pick only the JNI pieces they need.

## Risks
The search logic contains a large amount of platform-specific path knowledge, so stale hard-coded layouts are a long-term maintenance risk. Framework toggling on macOS is subtle and can affect which headers match which libraries. If neither C nor C++ is enabled, the module must assume `jni_md.h` is optional rather than prove it. Android aliasing of `NativeHelper` to `JVM` is pragmatic, but downstream code must still distinguish true JVM support from DVM-compatible shims when that matters.

## Test/Build Signals
The primary build-time signals are successful `find_library()` and `find_path()` results plus the compile probe that checks whether `jni.h` is self-sufficient. On Android, successful parsing of `source.properties` provides package-version data that can also satisfy versioned `find_package(JNI ...)` requests.
