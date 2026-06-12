# Research: sources/gcc/gcc/read-rtl-function.h

## Purpose

This header exposes the public entry points for the RTL function-dump reader implemented in `read-rtl-function.cc`. Its job is narrowly scoped: declare the APIs that let other GCC code load a serialized RTL function from a file or from a source-location-bounded fragment.

## Important APIs/Data Structures

- `bool read_rtl_function_body (const char *path);`
  - parses an RTL function dump from a filesystem path
- `bool read_rtl_function_body_from_file_range (location_t start_loc, location_t end_loc);`
  - parses a function dump embedded in an existing source file using GCC source locations
- There are no local structs or classes in this header; it is purely an interface declaration surface.

## Control Flow

1. A caller includes this header and invokes one of the two exported functions.
2. The implementation in `read-rtl-function.cc` initializes RTL state, runs a `function_reader`, and returns `true` or `false` depending on parse success.
3. The range-based API additionally validates that both locations refer to the same file and that the start precedes the end before parsing.

## Dependencies

- Relies on GCC’s `location_t` type being available before inclusion or through transitive headers in including translation units.
- Couples directly to `read-rtl-function.cc`, which provides the only implementations.

## Integration Points

- Used by code that wants to import textual RTL back into GCC, including `__RTL`-style compilation support and selftest/debug tooling.
- Forms the narrow public interface between generic callers and the much larger parser/runtime reconstruction logic in the `.cc` file.

## Risks

- Because the header is intentionally minimal, callers must already know the initialization context and semantics of the imported RTL; the interface itself does not communicate environmental prerequisites.
- The range-based API depends on `location_t` fidelity. If source locations are synthetic, stale, or span different files, parsing fails before any reconstruction work begins.
- Any implementation signature drift in the `.cc` file would surface immediately as compile or link failures because this header declares the canonical interface.

## Test/Build Signals

- The header’s main build signal is successful compilation and linking against `read-rtl-function.cc`.
- Behavioral coverage comes indirectly from the selftests in the implementation file, since the header contains no executable logic of its own.
