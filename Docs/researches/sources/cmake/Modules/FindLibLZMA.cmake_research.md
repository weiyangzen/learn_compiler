# Research: sources/cmake/Modules/FindLibLZMA.cmake

## Purpose
`FindLibLZMA.cmake` discovers the XZ/liblzma compression library, verifies that it exposes key modern APIs, and exports a configuration-aware `LibLZMA::LibLZMA` target.

## Important APIs/Data Structures
The module publishes `LibLZMA_FOUND`, `LibLZMA_VERSION`, `LIBLZMA_VERSION`, `LIBLZMA_INCLUDE_DIRS`, `LIBLZMA_LIBRARIES`, `LIBLZMA_LIBRARY_RELEASE`, `LIBLZMA_LIBRARY_DEBUG`, and three sanity-check booleans: `LIBLZMA_HAS_AUTO_DECODER`, `LIBLZMA_HAS_EASY_ENCODER`, and `LIBLZMA_HAS_LZMA_PRESET`. It also relies on `SelectLibraryConfigurations.cmake` to collapse debug/release artifacts.

## Control Flow
The finder locates `lzma.h` and either honors a preseeded `LIBLZMA_LIBRARY` or searches separate release and debug library names before normalizing them. If `lzma/version.h` exists, it parses major, minor, and patch macros and assembles both modern and deprecated version variables. The module then performs a more meaningful validation step than many simple finders: it picks one concrete library file and uses `check_library_exists()` to confirm the presence of `lzma_auto_decoder`, `lzma_easy_encoder`, and `lzma_lzma_preset`, explicitly trying to avoid older incompatible codebases. `find_package_handle_standard_args()` requires all three symbol checks in addition to the header and library. On success, the module creates `LibLZMA::LibLZMA` with configuration-specific imported locations where available.

## Dependencies
It depends on `SelectLibraryConfigurations.cmake`, `CheckLibraryExists.cmake`, and `FindPackageHandleStandardArgs.cmake`.

## Integration Points
Downstream code should prefer `LibLZMA::LibLZMA`, which captures include directories and the chosen library artifact. The symbol-check booleans are also useful diagnostics when a system library is too old or packaged strangely.

## Risks
The sanity checks validate symbol presence in one selected binary, but they do not prove headers and all build configurations match perfectly. Static/shared naming conventions vary across platforms, so release/debug guessing can miss atypical packages. Version reporting depends on the presence of `lzma/version.h`.

## Test/Build Signals
The best build signals are the three `check_library_exists()` results. Secondary signals are header discovery, optional version parsing, and successful construction of the imported target with release/debug locations.
