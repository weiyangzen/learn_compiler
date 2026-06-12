# Research: sources/cmake/Modules/CMakeFindCodeBlocks.cmake

## Purpose
This helper prepares metadata for the CodeBlocks extra generator by locating the IDE executable, discovering compiler predefined state, and choosing default parallel make arguments. It is not a project-facing package finder; it is generator support glue.

## Important APIs/data structures
Important variables are `CMAKE_CODEBLOCKS_EXECUTABLE`, `CMAKE_OPEN_PROJECT_COMMAND`, `CMAKE_CODEBLOCKS_MAKE_ARGUMENTS`, and `CMAKE_CODEBLOCKS_COMPILER_ID`. It also indirectly populates `CMAKE_EXTRA_GENERATOR_*` caches by including the compiler-macro helper module.

## Control flow
The module first runs `find_program` for `codeblocks` and, if found, defines an open-project command template using `<PROJECT_FILE>`. It then includes `CMakeExtraGeneratorDetermineCompilerMacrosAndIncludeDirs.cmake` to cache compiler macros and include directories, counts processors, and if the host is Unix and the chosen build tool name matches `make`, seeds `CMAKE_CODEBLOCKS_MAKE_ARGUMENTS` with a `-jN` default. Finally it exposes a cache string that lets users override the autodetected CodeBlocks compiler id.

## Dependencies
Dependencies include the external `codeblocks` executable, `ProcessorCount`, the compiler-macro helper module, and the previously chosen `CMAKE_MAKE_PROGRAM`. It assumes the extra generator has enough C/C++ compiler context to derive macros and include paths.

## Integration points
The CodeBlocks generator consumes the open-project command, default make arguments, and optional compiler id override when producing IDE project files. The compiler macro and include caches also improve CodeBlocks parsing and navigation within generated projects.

## Risks
The make-argument heuristic is intentionally simple and only keys on Unix plus a tool name containing `make`, so it may under-detect or over-detect parallel capability for alternative builders. It also delegates most environment introspection to the compiler-macro helper, inheriting that module's output-format fragility.

## Test/build signals
Successful setup yields a `CMAKE_OPEN_PROJECT_COMMAND` when CodeBlocks is installed and a cached `CMAKE_CODEBLOCKS_MAKE_ARGUMENTS`, often prefilled with `-jN`. Missing IDE executables do not cause fatal errors; the more visible symptoms are absent open-project integration or poor IDE parsing if macro extraction failed.
