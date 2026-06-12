# Research: sources/gcc/contrib/unicode/PropList.txt

## Purpose

`sources/gcc/contrib/unicode/PropList.txt` is a Unicode Character Database data file, not a program module. Its role is to publish binary Unicode properties as ranges and single code points, using the standard UCD text format declared in the header (`PropList-17.0.0.txt`, dated 2025-06-30, with a pointer to UAX #44) and then organized into property-specific blocks separated by comment banners. In this repository context, the file is best understood as an authoritative input artifact that downstream scripts or table generators consume to build Unicode-aware classification logic.

The contents cover properties that matter to lexical analysis, identifier handling, pattern parsing, punctuation classification, and text normalization-sensitive behavior. Examples include `White_Space`, `Bidi_Control`, `Join_Control`, `Pattern_White_Space`, `Pattern_Syntax`, `Other_ID_Start`, `Other_ID_Continue`, `Variation_Selector`, `Regional_Indicator`, and `Modifier_Combining_Mark`.

## Important APIs / Data Structures

This file has no callable API, but it does define a strict parse contract that functions as a data API for consumers:

- Header metadata:
  - Version and provenance are encoded in leading comments, including Unicode release (`17.0.0`) and generation date.
  - Documentation is anchored to the Unicode Character Database and UAX #44.
- Record format:
  - Each substantive line follows the shape `<codepoint-or-range> ; <Property> # <General_Category> [count] <name-or-range-comment>`.
  - Examples include singletons such as `0020 ; White_Space` and ranges such as `2000..200A ; White_Space`.
- Block structure:
  - Property sections are separated by `# ================================================`.
  - Each property block ends with a `# Total code points: N` checksum-like summary.
- Value encoding:
  - Code points are uppercase hexadecimal.
  - Ranges are inclusive.
  - Comments after `#` carry category tags and human-readable names, which are useful for debugging but are not the property key itself.

The principal data structures implied by the file are:

- A mapping from property name to a set of Unicode code points.
- A list of inclusive ranges plus singleton entries per property.
- Per-block totals that can be used as validation signals during generation.

The defined property blocks in this file are:

- `White_Space`
- `Bidi_Control`
- `Join_Control`
- `Dash`
- `Hyphen`
- `Quotation_Mark`
- `Terminal_Punctuation`
- `Other_Math`
- `Hex_Digit`
- `ASCII_Hex_Digit`
- `Other_Alphabetic`
- `Ideographic`
- `Diacritic`
- `Extender`
- `Other_Lowercase`
- `Other_Uppercase`
- `Noncharacter_Code_Point`
- `Other_Grapheme_Extend`
- `IDS_Binary_Operator`
- `IDS_Trinary_Operator`
- `IDS_Unary_Operator`
- `Radical`
- `Unified_Ideograph`
- `Other_Default_Ignorable_Code_Point`
- `Deprecated`
- `Soft_Dotted`
- `Logical_Order_Exception`
- `Other_ID_Start`
- `Other_ID_Continue`
- `ID_Compat_Math_Continue`
- `ID_Compat_Math_Start`
- `Sentence_Terminal`
- `Variation_Selector`
- `Pattern_White_Space`
- `Pattern_Syntax`
- `Prepended_Concatenation_Mark`
- `Regional_Indicator`
- `Modifier_Combining_Mark`

## Control Flow

The file itself contains no executable control flow, but it drives a predictable consumer-side flow:

1. Read header comments to determine Unicode version and format expectations.
2. Scan linearly through the file.
3. Ignore blank lines and comment separators except where metadata is needed.
4. For each data line, parse the code point or inclusive range, then associate it with the property named after the semicolon.
5. Treat `# Total code points: N` as a block-level verification signal.
6. Continue until `# EOF`.

A downstream generator can therefore be implemented as a single-pass parser with per-property accumulation. No cross-block backtracking is required because every record is self-describing. The only complexity is correct handling of singleton versus range entries and preserving the exact property spelling.

## Dependencies

Direct dependencies visible from this file are external standards rather than repository modules:

- Unicode Character Database conventions.
- UAX #44, which defines the file format and semantics referenced in the header.
- Unicode version `17.0.0`, which determines the property inventory and exact code point membership.

Consumer-side technical dependencies implied by the format are:

- A parser for hexadecimal code points and `A..B` inclusive ranges.
- Logic to strip comments without losing the primary property token.
- Optional validation against the `Total code points` summaries.

## Integration Points

Because only this file was in scope, the following integration points are inference-based but strongly supported by the property set:

- Unicode table generation:
  - The file is suitable as an upstream source for generated lookup tables used by compiler or tooling code.
- Lexer and parser classification:
  - `Pattern_White_Space`, `Pattern_Syntax`, `Dash`, `Hyphen`, `Quotation_Mark`, and `Terminal_Punctuation` align with tokenization and syntax-sensitive classification.
- Identifier policy:
  - `Other_ID_Start`, `Other_ID_Continue`, `ID_Compat_Math_Start`, and `ID_Compat_Math_Continue` align with language front ends that accept or reject Unicode identifier characters.
- Text safety and normalization handling:
  - `Bidi_Control`, `Join_Control`, `Variation_Selector`, `Deprecated`, and `Other_Default_Ignorable_Code_Point` support diagnostics or sanitization around visually confusable or layout-affecting characters.
- Character property helpers:
  - `White_Space`, `Hex_Digit`, `ASCII_Hex_Digit`, `Soft_Dotted`, `Diacritic`, and `Modifier_Combining_Mark` are natural inputs for low-level character predicates.

## Risks

- Version drift:
  - The file is explicitly tied to Unicode 17.0.0. Generated tables will change when the Unicode version changes, so consumers must not assume stable counts or stable membership across updates.
- Parser fragility:
  - Consumers that overfit to spacing, comment wording, or optional count annotations may break even if the semantic format remains valid.
- Silent truncation or partial ingestion:
  - If a consumer ignores later blocks or mishandles supplementary-plane code points such as `10D6E`, `10EAD`, or `1F1E6..1F1FF`, classification bugs will be subtle.
- Misuse of comments:
  - The authoritative property key is the token after `;`, not the human-readable name after `#`.
- Security-sensitive interpretation:
  - Properties like `Bidi_Control`, `Join_Control`, and ignorable/deprecated characters are relevant to spoofing, rendering ambiguity, and source review hazards. A toolchain that consumes this data incompletely may miss security-relevant cases.

## Test / Build Signals

The file provides several built-in validation signals even though it contains no executable tests:

- Provenance signal:
  - The header identifies the precise Unicode release and generation timestamp.
- Structural signal:
  - Each property block is clearly delimited and terminated with a `Total code points` line.
- Sanity-check signal:
  - Consumers can recompute each block's total and compare it to the declared count.
- Completion signal:
  - The file ends with `# EOF`, which is useful for detecting accidental truncation.

From a build perspective, this file should be treated as a generated-or-vendored source artifact whose change impact is data-driven. Any build step that consumes it should at minimum:

- fail on parse errors,
- validate block totals,
- handle supplementary-plane code points,
- and regenerate downstream Unicode tables deterministically when the file changes.
