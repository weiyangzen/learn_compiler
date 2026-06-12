# Research: sources/cmake/Modules/UseJava.cmake

## Purpose
Implements CMake’s legacy Java integration layer: building jars, copying resources, generating JNI headers, finding jars, producing javadocs, exporting jar targets, and installing jar-related artifacts.

## Important APIs/Data Structures
- Helper functions: `__java_copy_file`, `__java_lcat`, `__java_export_jar`, `__java_copy_resource_namespaces`, `__java_resolve_jar`, `__java_build_deplists`.
- Main public functions: `add_jar`, `INSTALL_JAR`, `INSTALL_JNI_SYMLINK`, `find_jar`, `create_javadoc`, `create_javah`, `export_jars`, `install_jar_exports`.
- Target properties written by `add_jar`: `INSTALL_FILES`, `JNI_SYMLINK`, `JAR_FILE`, `CLASSDIR`, `NATIVE_HEADERS_DIRECTORY`, `INSTALL_DESTINATION`.
- Working directories/scripts: `${CMAKE_CURRENT_BINARY_DIR}${CMAKE_FILES_DIRECTORY}/${target}.dir`, `UseJava/ClassFilelist.cmake`, `UseJava/ClearClassFiles.cmake`, `UseJava/Symlinks.cmake`, `UseJava/javaTargets.cmake.in`.
- Classpath/modulepath accumulators: `CMAKE_JAVA_INCLUDE_PATH_FINAL`, `_JAVA_COMPILE_DEPENDS`, `_JAVA_COMPILE_MODDEPENDS`.

## Control Flow
- The module enters a policy block with `CMP0140 NEW` so helpers can `return(PROPAGATE ...)`.
- `add_jar` parses named arguments, backfills legacy global variable inputs, creates an output directory, resolves entry point/manifest/native-header settings, and builds classpath/module-path dependency lists from external jars or other `add_jar` targets.
- It partitions `SOURCES` into Java compilation units, response files, ignored archive inputs, and resource files; `RESOURCES NAMESPACE ...` are copied through `__java_copy_resource_namespaces`.
- For Java sources, it writes a response file, clears stale class files via `ClearClassFiles.cmake`, runs `javac`, touches a stamp file, and generates `java_class_filelist` via `ClassFilelist.cmake`.
- It then creates the jar with `jar`, optionally creates versioned/unversioned symlinks via `Symlinks.cmake`, wraps the result in an `ALL` custom target, and records install/export properties.
- If `GENERATE_NATIVE_HEADERS` is requested, it creates an `INTERFACE` library exposing the generated native header directory and JNI include directories.
- Installation helpers read properties from the target and emit `install(FILES ...)` rules.
- `find_jar` manually tokenizes a mini argument language and then runs `find_file`.
- `create_javadoc` parses either package-based or file-based invocation styles and emits an `ALL` custom target plus install rule for generated docs.
- `create_javah` is gated by Java version, then builds `javah` commands and either returns generated file paths or wraps them in a custom target.
- `export_jars` and `install_jar_exports` generate import files from `JAR_FILE`/`INSTALL_DESTINATION` properties using the template script.

## Dependencies
- Requires `FindJava`-provided tools: `Java_JAVAC_EXECUTABLE`, `Java_JAR_EXECUTABLE`, `Java_JAVADOC_EXECUTABLE`, `Java_JAVAH_EXECUTABLE`, `Java_VERSION`.
- Optionally expects `JNI_INCLUDE_DIRS` when generating native headers.
- Uses helper scripts under `Modules/UseJava/`.
- Uses `cmake_language(EVAL CODE ...)` to assemble some `javac` commands.

## Integration Points
- Other CMake code can depend on `add_jar` targets directly, or consume their `JAR_FILE` and `CLASSDIR` properties.
- `INCLUDE_JARS` and `INCLUDE_MODULES` accept either target names created by `add_jar` or raw jar paths, so Java targets can compose internally or with external artifacts.
- Export helpers create imported `STATIC` library targets whose `JAR_FILE` and `IMPORTED_LOCATION` point to installed jars.
- `GENERATE_NATIVE_HEADERS` intentionally bridges Java compilation into downstream C/C++ targets through an `INTERFACE` library.

## Risks
- The module is highly stateful: it mixes target properties with many global variables (`CMAKE_JAVA_INCLUDE_PATH`, `CMAKE_JNI_TARGET`, `CMAKE_JAR_CLASSES_PREFIX`, legacy `CMAKE_JAVA_TARGET_*` knobs).
- Argument parsing in `find_jar` and `create_javadoc` is custom and fragile compared to `cmake_parse_arguments`.
- Resource handling still preserves legacy behavior where untagged non-`.java` sources are treated as raw resources with path-sensitive semantics.
- `create_javah` is deprecated and intentionally errors on JDK 10+.
- Symlink behavior is UNIX-oriented and depends on the helper script plus platform checks.
- The use of `ALL` custom targets means jars and javadocs build eagerly once added.

## Test/Build Signals
- Configure/build messages describe Java object compilation, jar creation, and resource copying.
- Successful builds leave a class-output directory, `java_class_filelist`, jar artifact, optional symlink, and optional generated native headers/javadocs.
- Version gates raise `FATAL_ERROR` for unsupported native-header or `javah` workflows.
