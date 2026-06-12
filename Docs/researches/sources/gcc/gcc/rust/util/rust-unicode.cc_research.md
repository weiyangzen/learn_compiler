# Research: sources/gcc/gcc/rust/util/rust-unicode.cc

## Purpose
This file implements Unicode-related utility logic for the GCC Rust frontend, centered on NFC normalization and Unicode character-property checks. It converts the static tables from `rust-unicode-data.h` into executable normalization, quick-check, and classification helpers, and also embeds selftests under `CHECKING_P`.

## Important APIs/data structures
- `binary_search_ranges` performs property membership queries over sorted half-open intervals.
- `lookup_cc` reads canonical combining classes from `CCC_TABLE`.
- `lookup_recomp` reads recomposition candidates from `RECOMPOSITION_MAP`, including a fallback probe using `(starter, 0)`.
- `recursive_decomp_cano`, `decomp_cano`, `sort_cano`, `compose_hangul`, and `recomp` form the NFC normalization pipeline.
- `nfc_quick_check` returns `QuickCheckResult::{YES, NO, MAYBE}` for a vector of `Codepoint`s.
- `nfc_normalize` runs quick-check first, then decomposition, canonical ordering, and recomposition.
- `Utf8String::nfc_normalize`, `is_alphabetic`, `is_numeric`, `is_nfc_qc_maybe`, `is_nfc_qc_no`, and `is_ascii_only` expose the public utility layer.
- Local aliases `codepoint_t` and `string_t` keep the normalization helpers focused on `Codepoint` vectors.

## Control flow
- `nfc_quick_check` performs a single pass over the input, rejecting out-of-order combining classes or `NFC_QC_NO` code points immediately and downgrading to `MAYBE` when needed.
- `nfc_normalize` returns the input unchanged on `YES`; otherwise it decomposes, canonically sorts combining marks, and recomposes.
- `decomp_cano` handles Hangul syllables algorithmically using the Unicode constants in this file, and defers non-Hangul decomposition to `recursive_decomp_cano`.
- `recomp` first calls `compose_hangul`, then scans for recomposition opportunities based on the current starter, canonical classes, and `lookup_recomp`.
- Property helpers delegate to the generated tables using binary search or map lookup.
- Under `CHECKING_P`, selftests validate quick-check classification, normalization examples including Hangul, and alphabetic/numeric property behavior.

## Dependencies
- Includes `rust-input-source.h` and uses `BufferInputSource::get_chars()` indirectly through `Utf8String::make_utf8_string` declared in the header.
- Uses `optional.h` for `tl::optional`, `selftest.h` for assertions, `rust-lex.h`, `rust-unicode.h`, and the generated tables in `rust-unicode-data.h`.
- Relies on `Codepoint` methods such as `is_supplementary_character()` and `as_string()`.

## Integration points
- Provides the implementation behind declarations in `rust-unicode.h`.
- Supplies normalization and property checks likely used by Rust lexing, identifier validation, or diagnostics that need Unicode-aware behavior.
- Selftests act as integration signals for the GCC checking build configuration.

## Risks
- `recomp` contains inline `FIXME: buggy?` comments around first-element handling, which signals known uncertainty in edge-case recomposition behavior.
- `nfc_quick_check` increments the loop index again for supplementary characters, so correctness depends on the exact semantics of `Codepoint` storage and could be fragile if assumptions change.
- `nfc_normalize` explicitly notes a missing optimization and currently normalizes the whole string after any `MAYBE`, which may be unnecessarily expensive.
- Recursive decomposition can deepen stack usage if fed long decomposition chains, though the data model suggests bounded Unicode-depth behavior.

## Test/build signals
- `rust_nfc_qc_test` checks `YES`, `MAYBE`, and `NO` quick-check cases.
- `rust_utf8_normalize_test` covers ASCII passthrough, canonical composition/decomposition cases, and several Hangul examples from Unicode normalization data.
- `rust_utf8_property_test` exercises positive and negative alphabetic cases plus numeric classification.
- Successful build requires this translation unit to link the public `Utf8String` and normalization API declared in `rust-unicode.h`.
