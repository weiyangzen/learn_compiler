# Research: sources/gcc/gcc/rust/util/rust-unicode-data.h

## Purpose
This header is a generated Unicode data container for the GCC Rust frontend utilities. It centralizes canonical decomposition and recomposition data, canonical combining classes, alphabetic and numeric property tables, and NFC quick-check ranges so the normalization and identifier/property helpers in `rust-unicode.cc` can run without external Unicode database parsing at runtime.

## Important APIs/data structures
- `NUM_ALPHABETIC_RANGES` and `NUM_NUMERIC_CODEPOINTS` document table sizes used by later `std::array` declarations.
- `DECOMPOSITION_MAP` maps a code point to its canonical decomposition sequence.
- `RECOMPOSITION_MAP` maps `(starter, combining)` pairs back to a composed code point during NFC recomposition.
- `CCC_TABLE` maps code points to canonical combining class integers.
- `ALPHABETIC_RANGES` is a sorted array of half-open intervals used for alphabetic-property membership checks.
- `NUMERIC_CODEPOINTS` is a sorted flat array used for numeric-property membership checks.
- `NFC_QC_NO_RANGES` and `NFC_QC_MAYBE_RANGES` encode Unicode NFC quick-check tables.

## Control flow
This file has no executable control flow. Its operational role is indirect: callers treat the maps and arrays as precomputed lookup state. The structure of the tables implies required lookup behavior in consumers:
- map lookups for sparse decomposition/recomposition/combining-class data,
- binary search over ordered ranges for alphabetic and NFC quick-check properties,
- binary search over ordered scalar values for numeric-property checks.

## Dependencies
- Includes `rust-system.h`, which supplies standard-library and project-level type support needed by `std::map`, `std::vector`, and `std::array`.
- Assumes the consuming code uses `uint32_t` code-point values and keeps the arrays sorted.

## Integration points
- `rust-unicode.cc` includes this header and drives all table access through helper functions such as `lookup_cc`, `lookup_recomp`, `is_alphabetic`, `is_numeric`, `is_nfc_qc_no`, and `is_nfc_qc_maybe`.
- The Rust UTF-8 normalization path depends on this file for canonical Unicode behavior without linking an external Unicode library.

## Risks
- Correctness depends entirely on generated table accuracy and sort order. A stale or malformed table would silently corrupt normalization or character-property decisions.
- The header is very large, so compile-time and memory costs are pushed into every translation unit that includes it directly.
- Map-heavy lookups trade simplicity for runtime overhead versus more compact generated search structures.

## Test/build signals
- The file is data-only, so its main build signal is successful inclusion and type-checking from `rust-unicode.cc`.
- Functional coverage comes indirectly from the selftests in `rust-unicode.cc`, which exercise NFC quick checks, normalization behavior, Hangul handling, and alphabetic/numeric property queries that all depend on these tables.
