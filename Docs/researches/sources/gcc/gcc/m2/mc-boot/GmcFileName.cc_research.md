# Research: sources/gcc/gcc/m2/mc-boot/GmcFileName.cc

## Purpose

`GmcFileName.cc` implements a small filename helper layer for the bootstrap compiler. It generates module-based output/source filenames, extracts extensions, and strips directory components using `DynamicStrings` rather than raw libc string handling.

## Important APIs/data structures

- Configuration constants
  - `MaxFileName`, `MaxStemName`, and `Directory`.
  - In this generated build both max values are `0`, meaning "no truncation" semantics.
- Public APIs
  - `mcFileName_calculateFileName`
  - `mcFileName_calculateStemName`
  - `mcFileName_extractExtension`
  - `mcFileName_extractModule`

There are no persistent structs or globals.

## Control flow

1. `mcFileName_calculateFileName`
   - Concatenates `module`, `'.'`, and `extension`, truncating only if `MaxFileName` is nonzero.
2. `mcFileName_calculateStemName`
   - Returns a slice of the module name up to `MaxStemName`; with zero in this build, that implies no effective truncation via `DynamicStrings_Slice` convention.
3. `mcFileName_extractExtension`
   - Checks whether `filename` ends with `ext` and, if so, returns the stem without that suffix.
4. `mcFileName_extractModule`
   - Finds the first directory separator and returns everything after it, or a duplicate of the whole string if none exists.

## Dependencies

- `GASCII.h`
- `GDynamicStrings.h`

The module intentionally avoids direct libc path handling and delegates string slicing to the generated string library.

## Integration points

- `GmcComp.cc` includes the header, indicating filename derivation participates in locating or naming compilation artifacts.
- Search/preprocess code likely uses these helpers when mapping module names to `.def`/`.mod` filenames or generated outputs.

## Risks

- `extractModule` uses the first slash rather than the last slash, so nested paths would return everything after the first directory component, not the basename. That may be intentional for this source layout, but it is a portability/behavior risk.
- The semantics of `DynamicStrings_Slice(..., 0, 0)` and zero max lengths are implicit; correctness depends on the string library's conventions.
- The directory separator is fixed to `'/'`, so non-Unix path formats are not handled here.

## Test/build signals

- Runtime tests should cover nested directories, filenames with and without the requested extension, and max-length truncation when configured differently.
- The no-op module init/fini functions show there is no hidden state, so testing is purely functional.
