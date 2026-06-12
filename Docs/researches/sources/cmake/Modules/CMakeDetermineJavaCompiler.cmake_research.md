# Research: sources/cmake/Modules/CMakeDetermineJavaCompiler.cmake

## Purpose
This module finds the Java tool trio needed by CMake's Java language support: the compiler (`javac`), runtime (`java`), and archiver (`jar`). It then snapshots the selected tools for reuse in later configure passes.

## Important APIs/data structures
It primarily sets `CMAKE_Java_COMPILER`, `CMAKE_Java_RUNTIME`, `CMAKE_Java_ARCHIVE`, optional `CMAKE_Java_COMPILER_ARG1`, the search path list `Java_BIN_PATH`, and the final `CMAKE_Java_COMPILER_ENV_VAR` value `JAVA_COMPILER`. Discovery is driven by environment variables `JAVA_COMPILER`, `JAVA_RUNTIME`, `JAVA_ARCHIVE`, and `JAVA_HOME`.

## Control flow
If the compiler is not already fixed, the module first honors explicit environment variables and emits `SEND_ERROR` diagnostics when their paths do not exist. It then builds a Windows- and Unix-oriented search path list from Java registry keys, `JAVA_HOME`, and common installation directories, uses `find_program` to locate `javac`, `java`, and `jar`, marks the compiler advanced, and writes the configured `CMakeJavaCompiler.cmake` snapshot.

## Dependencies
This module depends on the external Java toolchain executables and the `configure_file` template `CMakeJavaCompiler.cmake.in`. Unlike native compiled languages it does not use `CMakeDetermineCompilerId.cmake`, because Java support is modeled as tool lookup rather than vendor identification.

## Integration points
The discovered tools are later consumed by `CMakeJavaInformation.cmake` to populate compile and archive rules for `.java` and `.class` artifacts. The generated compiler snapshot also supports later configuration reloads and `try_compile`-style reuse of Java tool locations.

## Risks
The search path list is intentionally legacy-heavy and can miss nonstandard modern JDK layouts unless `JAVA_HOME` or explicit environment variables are set. Because invalid explicit tool paths only cause `SEND_ERROR` rather than an immediate fatal stop, downstream logic can see partially populated Java state if the configure continues.

## Test/build signals
Success is indicated by non-empty `CMAKE_Java_COMPILER`, `CMAKE_Java_RUNTIME`, and `CMAKE_Java_ARCHIVE` entries plus a generated `CMakeJavaCompiler.cmake`. Misconfiguration shows up as `SEND_ERROR` messages for bad environment-variable paths or later Java compile rule failures due to missing `javac` or `jar`.
