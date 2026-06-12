# Research: sources/cmake/Utilities/cmlibarchive/libarchive/CMakeLists.txt

## Purpose
This file defines the actual library target for CMake's vendored libarchive source set. It enumerates public headers, the large libarchive source list, platform-specific source additions, and the final static `cmlibarchive` target linked against dependency libraries discovered by the parent `CMakeLists.txt`.

## Important APIs/data structures
- `include_HEADERS` lists the public archive headers exposed by the target.
- `libarchive_SOURCES` is the central source manifest containing archive core logic, read/write paths, filter implementations, format handlers, crypto helpers, platform shims, and bundled `xxhash` support.
- `libarchive_MANS` tracks upstream man pages, even though CMake's vendored build does not install the full upstream package by default.
- Conditional source augmentation is driven by feature variables from the parent configuration:
  - `WIN32 AND NOT CYGWIN` adds Windows-specific implementations
  - `ARCHIVE_BLAKE2` adds bundled Blake2 sources
  - `ARCHIVE_ACL_*` selects platform ACL implementation files
- `ADD_LIBRARY(cmlibarchive STATIC ...)` creates the build product used by CMake itself.

## Control flow
The file starts by applying an Android-specific include path if needed. It then declares the static lists of headers, sources, and man pages.

Next, conditional blocks append platform or feature-specific source files based on variables set earlier by the parent vendored configuration. After the source list is complete, the script creates the `cmlibarchive` static library and links it against `${ADDITIONAL_LIBS}` collected by the parent feature-detection logic. A Windows precompiled-header rule is added when `CMake_BUILD_PCH` is enabled.

An upstream shared-library build block remains in the file behind `IF(0)`, documenting that CMake intentionally builds only the static in-tree library and not the full upstream package.

## Dependencies
- Depends on feature and library variables configured by [sources/cmake/Utilities/cmlibarchive/CMakeLists.txt](/home/sansha-2/Github/learn_compiler/sources/cmake/Utilities/cmlibarchive/CMakeLists.txt), especially `ADDITIONAL_LIBS`, `ARCHIVE_BLAKE2`, `ARCHIVE_ACL_*`, and `CMake_BUILD_PCH`.
- Uses the libarchive source tree under the same directory for all listed C and header files.
- On Android and Windows it depends on extra include paths or platform source files.

## Integration points
- This is the final handoff point from configuration into compilation for vendored libarchive.
- The resulting `cmlibarchive` target becomes the static archive library that the wider CMake build links against.
- Parent-generated `config.h` and include directories are expected to be in effect before this subdirectory is processed.

## Risks
- The source manifest is large and manually curated; missing or incorrectly conditioned files can cause platform-specific link or compile failures.
- The file assumes the parent configuration has already set all capability variables correctly; a stale or incorrect `ARCHIVE_*` flag can select the wrong platform source.
- Because only the static library path is active in CMake's vendored build, upstream shared-library or packaging changes may not be exercised here and can drift.

## Test/build signals
- Successful creation of `cmlibarchive` is the main build signal for the vendored subtree.
- The presence of conditional source additions for Windows, Blake2, and ACL variants reveals which parent-detected features materially alter the compiled source set.
- The retained but disabled upstream shared-library block is a maintenance signal that this file is a patched downstream variant rather than a pristine upstream build script.
