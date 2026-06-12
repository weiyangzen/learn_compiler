# Research: sources/cmake/Modules/FortranCInterface.cmake

## Purpose
This module detects how the active Fortran compiler mangles symbols so C and C++ code can call Fortran routines safely. It also provides a verification command that checks whether the chosen Fortran and C/C++ compilers can actually link a mixed-language program.

## Important APIs/data structures
- Detection result variables: `FortranCInterface_GLOBAL_FOUND`, `FortranCInterface_MODULE_FOUND`.
- Mangling detail variables: `FortranCInterface_GLOBAL_*`, `FortranCInterface_GLOBAL__*`, `FortranCInterface_MODULE_*`, `FortranCInterface_MODULE__*`, and corresponding `*_MACRO` expansions.
- `FortranCInterface_HEADER(file ...)`: generates a header mapping raw symbol names to the detected mangling convention.
- `FortranCInterface_VERIFY([CXX] [QUIET])`: runs a `try_compile()`-backed compatibility check.
- Working directories: `FortranCInterface_SOURCE_DIR` and `FortranCInterface_BINARY_DIR`.

## Control flow
The module guards against repeated inclusion with `if(FortranCInterface_SOURCE_DIR) return()`. It then:
- Verifies that both C and Fortran languages are enabled.
- Points `FortranCInterface_SOURCE_DIR` at the bundled `Modules/FortranCInterface` test project.
- Applies a MinGW path workaround for parentheses in source paths.
- Creates `FortranCInterface_BINARY_DIR` and includes `Detect.cmake` if detection has not been run yet.
- Includes the generated `Output.cmake` to load cached mangling results.

`FortranCInterface_HEADER()` parses keyword arguments, chooses output names and namespaces, emits macros for the detected mangling categories, optionally emits symbol-specific aliases, and materializes the header through `configure_file()`.

`FortranCInterface_VERIFY()` parses `CXX` and `QUIET`, ensures the requested language is enabled, builds the `Verify` subproject with `try_compile()`, caches `FortranCInterface_VERIFIED_C` or `FortranCInterface_VERIFIED_CXX`, and optionally turns failure output into a fatal error.

## Dependencies
- Internal files: the entire [`sources/cmake/Modules/FortranCInterface`](/home/sansha-2/Github/learn_compiler/sources/cmake/Modules/FortranCInterface/CMakeLists.txt:1) subtree, especially `Detect.cmake`, `Output.cmake.in`, `Macro.h.in`, and the `Verify` project.
- CMake primitives: `try_compile`, `configure_file`, `file(READ/WRITE)`, `message(CHECK_*)`.
- Toolchain state: enabled C, C++, and Fortran languages; compiler IDs and versions; linker flags; macOS architecture settings.

## Integration points
Consumers `include(FortranCInterface)`, use the generated mangling variables indirectly through `FortranCInterface_HEADER()`, and optionally call `FortranCInterface_VERIFY()` early in configuration to fail fast on incompatible compiler tuples. The module is an infrastructure layer for any project mixing Fortran with C or C++.

## Risks
- The whole flow depends on the bundled probe project matching real compiler mangling behavior closely enough.
- It caches outputs under `CMakeFiles/FortranCInterface`, so stale state can matter if toolchain inputs change in ways not fully captured by the invalidation rules.
- Mixed-language verification is only as representative as the small sample program; exotic runtime/linker problems may still slip through.

## Test/build signals
Positive signals are generated `Output.cmake`, true `FortranCInterface_*_FOUND` flags, generated headers from `FortranCInterface_HEADER()`, and cached `FortranCInterface_VERIFIED_C` or `_CXX` values after verification. Failure signals include missing enabled languages, failed detection build, unrecognized symbols, or a fatal verification error with captured `try_compile()` output.
