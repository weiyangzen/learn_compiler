# Research: sources/gcc/contrib/unicode/HangulSyllableType.txt

## Purpose

This file defines the Unicode `Hangul_Syllable_Type` property. It classifies Hangul jamo and precomposed Hangul syllables into the categories needed for Hangul composition/decomposition logic and for Unicode text segmentation rules. Unlisted code points default to `Not_Applicable`.

## Important APIs/Data Structures

- Record format: `codepoint` or `start..end ; property # general-category/count/name-comment`.
- Default mapping: `# @missing: 0000..10FFFF; Not_Applicable`.
- Property classes present in this snapshot:
  - `L` for leading jamo
  - `V` for vowel jamo
  - `T` for trailing jamo
  - `LV` for syllables containing leading+vowel only
  - `LVT` for syllables containing leading+vowel+trailing
- Data structures implied for consumers:
  - interval table for direct property lookup
  - enum for the five Hangul syllable classes plus default `NA`
  - optional generated fast path for the dense Hangul syllable block
- Embedded integrity markers:
  - property-section comments such as `# Hangul_Syllable_Type=Leading_Jamo`
  - `# Total code points:` totals for each section
  - terminating `# EOF`

## Control Flow

A consumer normally:

1. Reads the `@missing` rule and initializes the default state to `Not_Applicable`.
2. Parses the five explicit class sections into an interval map.
3. Emits either generated tables or a compact lookup routine.
4. Uses the looked-up class in higher-level Unicode logic.

The control flow is especially regular for precomposed syllables. `LV` entries appear as single code points spaced through the Hangul syllable block, while `LVT` entries fill the trailing members between those anchors in repeated 27-code-point ranges. That structure mirrors Hangul syllable composition rules and gives consumers two possible implementations: load the file literally, or recognize that much of the block is algorithmic and compressible.

## Dependencies

- Depends on UCD file conventions shared across Unicode property tables.
- Version-stamped as `HangulSyllableType-17.0.0.txt` dated 2025-01-27.
- Depends on consumers correctly supporting supplementary tables even though most data here sits in the Hangul and Hangul Jamo blocks.
- Depends conceptually on Unicode algorithms that distinguish Hangul jamo and syllable states, especially segmentation and normalization-oriented logic.

## Integration Points

- Static input for Unicode property generation under `sources/gcc/contrib/unicode`.
- Used by any implementation that needs Hangul-aware grapheme breaking or stateful text analysis.
- Closely related to `GraphemeBreakProperty.txt`: that file also contains `L`, `V`, `T`, `LV`, and `LVT` classes for grapheme segmentation, while this file is the dedicated Hangul syllable type source.
- Suitable for code generation into compiler/runtime Unicode support tables rather than direct runtime parsing.

## Risks

- Consumers may assume Hangul behavior can be derived only from arithmetic formulas and skip the source table; that can hide version drift if Unicode expands or refines the data.
- Parsers must treat ranges as inclusive and preserve ordering; mistakes in the dense `LVT` ranges would corrupt large parts of the syllable block.
- The distinction between `LV` and `LVT` is semantically important. Collapsing them loses information needed by segmentation and composition logic.
- Unlisted code points must map to `Not_Applicable`; treating them as an error would break non-Hangul text.
- The dense, repetitive structure invites over-optimized handwritten parsers that may accidentally infer patterns instead of reading the file as authoritative data.

## Test/Build Signals

- The file has 858 lines and clean section boundaries, which is a good fit for generated-table validation.
- Per-section totals are available for consistency checks: `L`, `V`, `T`, `LV`, and `LVT` each end with a `# Total code points:` summary.
- Presence of `# EOF` provides a simple truncation check.
- No build recipe or executable logic is embedded here; useful tests would verify parser output counts, default handling, and sample lookups around `1100`, `AC00`, and `D7A3`.
