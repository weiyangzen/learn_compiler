# Research: sources/cmake/Modules/FindMotif.cmake

## Purpose

`FindMotif.cmake` is a minimal Unix-oriented discovery module for the Motif or LessTif GUI toolkit. It resolves the include directory and library path needed to compile and link Motif-based targets.

## Important APIs/data structures

- Public entry point: `find_package(Motif)`.
- Cache/result variables:
  - `MOTIF_INCLUDE_DIR`
  - `MOTIF_LIBRARIES`
  - `Motif_FOUND`
  - deprecated alias `MOTIF_FOUND`
- Uses `find_path`, `find_library`, and `find_package_handle_standard_args`.

## Control flow

1. If on `UNIX`, search for `Xm/Xm.h`, with `/usr/openwin/include` as an extra hint.
2. Search for the `Xm` library, with `/usr/openwin/lib` as an extra hint.
3. Pass both variables into `find_package_handle_standard_args`.
4. Mark the cache entries advanced.

There is no imported target created by the module itself; the documentation shows users how to create one manually.

## Dependencies

- Depends only on CMake's generic find commands and `FindPackageHandleStandardArgs`.
- Assumes a Motif-style header layout and library naming convention.

## Integration points

- Consumed directly by GUI projects calling `find_package(Motif)`.
- Exposes raw include/library variables for manual target wiring.
- The example documentation suggests a conventional `Motif::Motif` interface target, but that target is not emitted by this module.

## Risks

- Detection is intentionally shallow and Unix-only, so custom installations outside the hinted paths rely entirely on generic CMake search behavior.
- Absence of an imported target means downstream projects have to model usage requirements themselves.
- The module does not distinguish between Motif implementations or versions.

## Test/build signals

- Success signal is simply whether both the header and library are found.
- There is no compile-time validation probe, so discovery does not guarantee ABI compatibility beyond file presence.
