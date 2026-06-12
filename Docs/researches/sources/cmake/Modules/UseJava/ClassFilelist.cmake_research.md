# Research: sources/cmake/Modules/UseJava/ClassFilelist.cmake

## Purpose
Creates a filtered `java_class_filelist` file listing compiled `.class` files relative to the Java class output directory so `jar` can consume them cleanly.

## Important APIs/Data Structures
- Inputs: `CMAKE_JAVA_CLASS_OUTPUT_PATH`, optional `CMAKE_JAR_CLASSES_PREFIX`.
- Uses `file(GLOB_RECURSE ...)`, `file(RELATIVE_PATH ...)`, and `file(WRITE ...)`.
- Output artifact: `${CMAKE_JAVA_CLASS_OUTPUT_PATH}/java_class_filelist`.

## Control Flow
- Verifies the class output directory variable exists and points to an existing directory.
- Either glob-recurses all class files or only those beneath each class-prefix subdirectory.
- Converts each absolute class file path to a relative path and writes a newline-delimited file list.
- Missing path state triggers `SEND_ERROR`.

## Dependencies
- Invoked from `UseJava.cmake` after `javac` runs.
- Relies on the build tree layout established by `add_jar`.

## Integration Points
- The generated file is later passed to the `jar` command as `@java_class_filelist`.
- Prefix filtering supports generating multiple jars from the same class tree.

## Risks
- Uses globbing, so class discovery is filesystem-state dependent.
- Emits `SEND_ERROR` rather than a hard `FATAL_ERROR`, which may allow later logic to proceed in a broken state.

## Test/Build Signals
- Presence and contents of `java_class_filelist` are the main signals.
- `message(STATUS "JAR_CLASS_PREFIX: ...")` exposes prefix-filter decisions during execution.
