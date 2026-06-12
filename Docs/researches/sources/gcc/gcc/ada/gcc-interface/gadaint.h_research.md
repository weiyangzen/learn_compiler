# Research: sources/gcc/gcc/ada/gcc-interface/gadaint.h

## Purpose

`gadaint.h` is a deliberately narrow bridge header between the Ada back end (`gigi`) and the GNAT runtime-side file utility implementation in `adaint.c`. Its stated reason for existing is namespace hygiene on Windows: `adaint.h` pulls in too much platform-specific macro surface, so this wrapper exposes only the symbol the GCC Ada back end needs.

## Important APIs/data structures

- `extern char *__gnat_to_canonical_file_spec (char *);`
  This is the file's only API. It advertises a C-linkage helper that canonicalizes a file specification string and returns a `char *`.
- `extern "C"` guards
  The header is consumable from both C and C++, which matters because the Ada GCC interface sources are C++.
- Include guard `GCC_ADAINT_H`
  Prevents multiple inclusion and makes the header safe to include widely in the back end.

There are no local structs, enums, or macros beyond the include guard. That minimalism is the point of the file.

## Control flow

This header contains no executable logic. The effective control flow is indirect:

1. A GCC Ada interface source includes `gadaint.h`.
2. That source calls `__gnat_to_canonical_file_spec` when it needs a normalized path string.
3. Execution transfers into the implementation provided by GNAT runtime support code, not this header.

## Dependencies

- C/C++ compilation model for the `extern "C"` boundary.
- An implementation of `__gnat_to_canonical_file_spec` supplied outside this header, described in the comment as coming from `adaint.c`.
- Callers in the GCC Ada interface that need canonical path handling without importing the full `adaint.h` macro set.

## Integration points

- Included from GCC Ada back-end code, especially code in or adjacent to `gigi`, where path normalization is needed.
- Acts as an ABI declaration point between GCC Ada front/back-end code and GNAT low-level runtime helpers.
- Prevents Windows macro pollution from leaking into the C++ back-end compilation units.

## Risks

- The declaration must stay exactly synchronized with the real implementation. Any signature drift would fail at link time or, worse, mis-handle returned strings.
- Because the contract is opaque here, ownership/lifetime of the returned `char *` is not documented locally; misuse is possible if callers assume the wrong allocation semantics.
- The wrapper can become stale if additional `adaint.c` helpers are needed and developers bypass it by including the heavier `adaint.h`.

## Test/build signals

- The file is a pure declaration header, so breakage will usually surface as compile or link failures rather than runtime unit tests.
- The explicit Windows namespace-pollution comment is a build signal: this header exists to keep problematic platform macros out of GCC Ada interface builds.
- Successful consumers are those C++ back-end files that compile cleanly while resolving `__gnat_to_canonical_file_spec` at link time.
