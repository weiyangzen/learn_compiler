# Research: sources/gcc/gcc/m2/mc-boot/GmcFileName.h

## Purpose

`GmcFileName.h` declares the filename utility interface used by the bootstrap compiler to derive file paths from module names and to strip extensions or directory prefixes from filenames.

## Important APIs/data structures

- `mcFileName_calculateFileName(DynamicStrings_String module, DynamicStrings_String extension)`
- `mcFileName_calculateStemName(DynamicStrings_String module)`
- `mcFileName_extractExtension(DynamicStrings_String filename, DynamicStrings_String ext)`
- `mcFileName_extractModule(DynamicStrings_String filename)`

The API is purely functional and string-oriented; there are no exported structs.

## Control flow

Callers use the API to:

1. Build a filename from a module name and extension.
2. Derive a stem name when the toolchain wants a shortened module-derived base.
3. Remove a known suffix extension.
4. Recover the module-ish portion of a path string.

## Dependencies

- `GDynamicStrings.h`
- Standard generated support headers and `bool`.

## Integration points

- Included by compiler-driver code and likely by search/output helpers needing module-to-file mapping.
- The DynamicStrings-based interface matches the rest of the bootstrap frontend's string conventions.

## Risks

- Path semantics are hidden in the implementation, so callers may incorrectly assume basename extraction or platform neutrality.
- Returned values are `DynamicStrings_String`, meaning ownership/lifetime follows the string runtime rather than raw C string rules.

## Test/build signals

- Compile-time success validates the string type contract.
- Functional tests should verify extension stripping and module extraction against the actual source-file naming rules used by the compiler.
