# Research: sources/cmake/Modules/CMakeJavaInformation.cmake

## Purpose
This module defines the default compile and archive rules for Java sources after the Java toolchain has been located. It is the rule-construction counterpart to `CMakeDetermineJavaCompiler.cmake`.

## Important APIs/data structures
Important variables include `CMAKE_Java_CREATE_STATIC_LIBRARY`, `CMAKE_Java_COMPILE_OBJECT`, `CMAKE_INCLUDE_FLAG_Java`, `CMAKE_INCLUDE_FLAG_SEP_Java`, `CMAKE_Java_USE_LINKER_INFORMATION`, and user override paths `CMAKE_USER_MAKE_RULES_OVERRIDE` and `CMAKE_USER_MAKE_RULES_OVERRIDE_Java`.

## Control flow
The file first loads user override modules and saves their resolved paths for reuse in `try_compile`. It then defines a default archive rule using `jar -cf` over the output directory because compiling a single `.java` source can yield multiple `.class` files, defines the default `javac` compile rule to emit classes under `<OBJECT_DIR>`, chooses classpath separator syntax based on Windows vs non-Windows, and marks Java as not using linker-information parsing.

## Dependencies
The module depends on the Java tool variables produced earlier (`CMAKE_Java_COMPILER`, `CMAKE_Java_ARCHIVE`) and on optional user override modules. It does not include general language information helpers because Java support is relatively self-contained.

## Integration points
Generators consume the rule variables defined here to compile Java sources and package class files into jar archives. The saved override paths also matter for consistency when CMake performs nested configure checks that need to reproduce Java rules.

## Risks
The static-library rule intentionally archives the whole object directory rather than explicit object lists, which matches Java semantics but can surprise maintainers expecting native-language behavior. Override files can also change rule variables in ways that only become visible during the build, since this module deliberately allows them to run before defaults are frozen.

## Test/build signals
Success leaves usable compile and archive command templates plus a correct classpath separator for the host platform. Failures typically appear later when `javac` or `jar` invocations do not match the installed toolchain or when override files inject invalid command templates.
