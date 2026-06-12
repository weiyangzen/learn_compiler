# Research: sources/cmake/Utilities/cmzlib/CMakeLists.txt

## Purpose
This CMake file defines the vendored `cmzlib` static/shared library target inside CMake's utilities tree and installs its copyright notice as documentation.

## Important APIs/Data Structures
- `project(cmzlib C)`: scopes the utility as a C project.
- Compiler warning suppression branch on `CMAKE_C_COMPILER_ID`.
- `add_library(cmzlib ...)`: lists the zlib source set used to build the library.
- `install(FILES Copyright.txt DESTINATION ${CMake_INSTALL_DOC_DIR}/cmzlib)`.

## Control Flow
The file first selects warning-suppression flags based on compiler family, intentionally muting warnings so the vendored third-party code is built without requiring local source cleanups. It then declares the `cmzlib` target from a fixed list of zlib implementation files and finally installs `Copyright.txt` into CMake's documentation tree.

## Dependencies
- CMake language and a surrounding build that defines `CMake_INSTALL_DOC_DIR`.
- The listed zlib source files in the same directory.
- Compiler IDs matching the supported warning branches or falling back to no additional flags.

## Integration Points
- Provides the build-system entry point that compiles `adler32.c`, `compress.c`, `crc32.c`, and the rest of the vendored zlib sources into a reusable target.
- The installed copyright file satisfies redistribution requirements for the bundled third-party code.

## Risks
- Warning suppression is broad (`-w` or `-woffall`), so genuine integration issues in vendored code could be hidden during builds.
- The source list is manual; missing new upstream files or stale removed files would surface only at configure/build time.

## Test/Build Signals
- Successful configure/build of the `cmzlib` target is the main signal.
- Installation should place `Copyright.txt` under `${CMake_INSTALL_DOC_DIR}/cmzlib`.
- No tests are declared in this file.
