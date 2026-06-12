# Research: sources/cmake/Modules/FindHSPELL.cmake

## Purpose
`FindHSPELL.cmake` locates the Hspell headers and library, extracts a simple major/minor version from `hspell.h`, and publishes standard package-found variables.

## Important APIs/Data Structures
The exported data is `HSPELL_FOUND`, `HSPELL_VERSION`, `HSPELL_VERSION_MAJOR`, `HSPELL_VERSION_MINOR`, `HSPELL_INCLUDE_DIR`, and `HSPELL_LIBRARIES`. Version parsing is driven by macros in `hspell.h`.

## Control Flow
The module finds the include directory and the `hspell` library, optionally parses version macros from the header, validates with `find_package_handle_standard_args`, marks cache variables advanced, and restores the temporary CMP0159 policy change.

## Dependencies
Its dependencies are minimal: `FindPackageHandleStandardArgs` and a header layout that defines `HSPELL_VERSION_MAJOR` and `HSPELL_VERSION_MINOR`.

## Integration Points
Consumers use `find_package(HSPELL)` and then manually add include paths and libraries. The module does not create imported targets.

## Risks
The file is small but brittle with respect to header macro format. It uses `HSPELL_LIBRARIES` as both the cache variable name and final public library list, which works but is inconsistent with more modern modules.

## Test/Build Signals
Success is indicated by both header and library discovery plus a parseable version string. Failure is generally a straightforward missing package or a header without the expected version macros.
