# Research: sources/cmake/Modules/FindJava.cmake

## Purpose
`FindJava.cmake` locates Java command-line tools for runtime and development workflows, parses the installed Java version, and supports component-based requests such as `Runtime`, `Development`, `IdlJ`, and `JarSigner`.

## Important APIs/Data Structures
Public variables include `Java_JAVA_EXECUTABLE`, `Java_JAR_EXECUTABLE`, `Java_JAVAC_EXECUTABLE`, `Java_JAVAH_EXECUTABLE`, `Java_JAVADOC_EXECUTABLE`, `Java_IDLJ_EXECUTABLE`, `Java_JARSIGNER_EXECUTABLE`, `Java_VERSION*`, and per-component booleans like `Java_Runtime_FOUND`. Legacy aliases `JAVA_RUNTIME`, `JAVA_ARCHIVE`, and `JAVA_COMPILE` are populated at the end. `_JAVA_HINTS` and `_JAVA_PATHS` are the core search lists.

## Control Flow
The module begins by loading `CMakeFindJavaCommon.cmake`, which populates common Java-home hints. On Windows it queries JavaSoft registry keys, sorts discovered versions in descending natural order, and turns each Java home into a `/bin` hint. It then searches for `java`, executes `java -version`, and parses multiple vendor-specific output formats, including classic Sun/OpenJDK strings, early-access OpenJDK builds, and Kaffe. After that it locates companion tools such as `jar`, `javac`, `javah`, `javadoc`, `idlj`, and `jarsigner`. If the caller specified components, the module maps each component to a required-variable set and uses `find_package_handle_standard_args(... HANDLE_COMPONENTS VERSION_VAR Java_VERSION)`. Without components, it defaults to a development-style requirement set, with `javah` required only for Java versions below 10 because that tool was removed later.

## Dependencies
It depends on `CMakeFindJavaCommon.cmake`, `FindPackageHandleStandardArgs.cmake`, `execute_process()`, Windows registry queries, and the Java executable itself for version reporting.

## Integration Points
`FindJNI.cmake` consumes the legacy aliases and adjacent installation layout assumptions from Java tools discovered here. Build scripts can also use the per-tool executable variables directly or pair this module with `UseJava`.

## Risks
Version parsing is regex-heavy and vendor-output dependent, so unusual JDK builds may only be partially recognized. The hard-coded fallback paths are old and incomplete by modern standards. The component model treats tool presence as the main success criterion, so a mixed installation can satisfy `Runtime` but fail `Development` in non-obvious ways.

## Test/Build Signals
The decisive signals are successful program discovery and a successful `java -version` execution. The module also encodes a useful build compatibility signal by dropping `javah` from default requirements for Java 10 and newer.
