# Chunk Research: chunk_4228847e0c0a_0001

Source path: `sources/gcc/contrib/unicode/DerivedNormalizationProps.txt`
Line range: 1-3380

## Overview

This chunk is the opening portion of the generated Unicode Character Database file `DerivedNormalizationProps-17.0.0.txt`, dated 2025-01-27. It is data, not executable code. The file supplies derived normalization properties consumed by GCC Unicode table generators, especially `libcpp/makeucnid.cc` and `gcc/rust/util/make-rust-unicode.py`.

Within this range the file contains complete sections for:

- `FC_NFKC_Closure` / `FC_NFKC`, deprecated since Unicode 6.0.0, with 664 mapping records.
- `Full_Composition_Exclusion`, with 74 explicit records in this chunk and 1120 total code points after ranges expand.
- `NFD_Quick_Check=No`, with 253 range records and 13253 total code points.
- `NFC_Quick_Check=No` and `NFC_Quick_Check=Maybe`, with 74 `N` records and 50 `M` records, covering 1120 and 132 code points respectively.
- `NFKD_Quick_Check=No`, with 560 records and 17086 total code points.
- `NFKC_Quick_Check=No` and `NFKC_Quick_Check=Maybe`, with 395 `N` records and 50 `M` records in this chunk, covering 4965 and 132 code points respectively.
- Deprecated expansion marker sections for `Expands_On_NFD`, `Expands_On_NFC`, `Expands_On_NFKD`, and `Expands_On_NFKC`.

The chunk also begins the `NFKC_Casefold (NFKC_CF)` mapping section at line 2984. That table is incomplete here: this chunk ends at line 3380 on `042A ; NFKC_CF; 044A`, in the middle of Cyrillic uppercase-to-lowercase casefold mappings.

## APIs And Data Contracts

The file format is the UCD semicolon-delimited property format:

- Binary/range properties use `codepoint-or-range ; property`.
- Quick-check properties use `codepoint-or-range ; *_QC ; N` or `M`.
- Mapping properties use `codepoint-or-range ; property ; mapping-codepoints`.
- Comments after `#` carry general category, range counts, and character names but are not part of the machine-readable key.
- `@missing` comments establish defaults: omitted `NFD_QC`, `NFC_QC`, `NFKD_QC`, and `NFKC_QC` values are `Yes`; omitted `NFKC_CF` values map to the code point itself.

Important parser-facing property names visible in this chunk are `FC_NFKC`, `Full_Composition_Exclusion`, `NFD_QC`, `NFC_QC`, `NFKD_QC`, `NFKC_QC`, `Expands_On_*`, and `NFKC_CF`.

Downstream GCC consumers use only part of the visible surface:

- `gcc/rust/util/make-rust-unicode.py` reads `Full_Composition_Exclusion` and `NFC_QC` records. It appends composition-exclusion ranges and splits `NFC_QC` records into `NFC_QC_NO_RANGES` and `NFC_QC_MAYBE_RANGES`.
- `libcpp/makeucnid.cc` scans lines for literal substrings `; NFC_QC; N`, `; NFKC_QC; N`, and `; NFC_QC; M`, then marks `not_NFC`, `not_NFKC`, and `maybe_not_NFC` flags for every code point in each range.
- `sources/gcc/contrib/unicode/README` documents this file as one of the checked-in Unicode inputs used to regenerate `libcpp/ucnid.h` and related Unicode support tables.

No in-tree consumer found in this subset appears to parse `FC_NFKC`, `Expands_On_*`, or `NFKC_CF` from this file directly, although those sections remain part of the upstream UCD contract.

## Control Flow

There is no runtime control flow in this chunk. The effective data flow for regeneration is:

1. A generator opens `DerivedNormalizationProps.txt`.
2. It scans line by line, ignoring comments and blank lines.
3. For selected property names or literal quick-check patterns, it parses the first field as either one code point or an inclusive range.
4. It applies the parsed range to generator state:
   - Rust generator: collects range arrays for NFC quick-check and composition exclusions.
   - libcpp generator: sets per-code-point normalization flags over full Unicode scalar arrays.
5. Later generator stages combine these flags with `UnicodeData.txt`, `DerivedCoreProperties.txt`, and GCC-specific identifier tables to emit C/C++ lookup tables.

Section order is meaningful mainly for humans and for simple scanners. The downstream code does not require a full semantic parse of all preceding sections, but it assumes the exact property spellings and semicolon spacing patterns continue to match the current UCD file.

## State

This chunk establishes several independent state tables for consumers:

- `Full_Composition_Exclusion` marks code points excluded from canonical recomposition. The Rust generator uses this to avoid emitting recomposition pairs for excluded characters.
- `NFC_QC=No` marks characters that are definitely not NFC-normalized as individual code points. Both Rust and libcpp consume this.
- `NFC_QC=Maybe` marks context-dependent cases, usually combining marks, requiring surrounding-character analysis. Both Rust and libcpp consume this; libcpp later uses these flags when generating contextual NFC checks for identifiers.
- `NFKC_QC=No` marks characters that are definitely not NFKC-normalized. `libcpp/makeucnid.cc` consumes `N` records only; it ignores `NFKC_QC=Maybe` in this source.
- `NFD_QC`, `NFKD_QC`, `Expands_On_*`, `FC_NFKC`, and `NFKC_CF` encode additional normalization-derived facts. They are visible state in the data file but are not used by the GCC consumers identified above.

The `NFKC_CF` section has an extra state convention: an empty mapping means the character maps to nothing. This appears in this chunk for default-ignorable code points such as `00AD` and `034F`.

## Dependencies

This chunk depends on Unicode 17.0.0 UCD semantics and formatting. The header points to Unicode Standard Annex #44 documentation and Unicode terms of use.

Operational dependencies are external to this data file:

- `UnicodeData.txt` supplies canonical decomposition and combining-class data needed to interpret composition exclusions and quick-check properties.
- `DerivedCoreProperties.txt` supplies identifier-related properties used by libcpp and Rust Unicode generation.
- `CaseFolding.txt` and default-ignorable definitions are referenced by the derivation comments for `FC_NFKC` and `NFKC_CF`, although they are not parsed from this chunk by the observed GCC code.

## Risks

- The file is generated upstream data; manual edits would risk breaking Unicode conformance and reproducibility.
- `libcpp/makeucnid.cc` uses substring matching with exact spacing, for example `; NFC_QC; N`. If a future UCD release changes spacing while preserving semantics, that parser could silently miss records.
- `make-rust-unicode.py` parses semicolon fields more structurally, but it asserts that `NFC_QC` values are only `N` or `M`; unexpected values or altered property names would abort generation.
- Binary property records in this chunk have no third data field. Generic parsers must tolerate absent/empty mapping fields for `Full_Composition_Exclusion` and `Expands_On_*`.
- Mapping records may contain multiple code points or an intentionally empty mapping. `NFKC_CF` includes both cases, so consumers that eventually parse this section need list-valued mappings and deletion mappings.
- This chunk cuts through `NFKC_CF`; any per-file or per-section analysis must merge with the following chunk before claiming complete NFKC casefold coverage.
- `NFKC_QC=Maybe` records are present but ignored by the identified libcpp parser. That may be intentional for identifier validation, but it is a visible semantic gap to confirm against Unicode normalization requirements.

## Unresolved Cross-Chunk References

- `NFKC_CF` begins in this chunk and continues through later chunks. Complete totals, range coverage, and stability guarantees cannot be assessed from this chunk alone.
- Later sections for `NFKC_Simple_Casefold (NFKC_SCF)` and `Changes_When_NFKC_Casefolded (CWKCF)` are outside this range.
- The `Total code points: 10583` count for `NFKC_CF` appears after line 9180, outside this chunk.
- Any merged report should reconcile whether GCC intentionally ignores `FC_NFKC`, `Expands_On_*`, `NFKC_CF`, `NFKC_SCF`, `CWKCF`, and `NFKC_QC=Maybe`, or whether those are only carried because this file mirrors upstream UCD wholesale.
