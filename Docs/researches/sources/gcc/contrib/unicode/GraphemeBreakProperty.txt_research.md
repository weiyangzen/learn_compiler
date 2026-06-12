# Research: sources/gcc/contrib/unicode/GraphemeBreakProperty.txt

## Purpose

This file is a Unicode Character Database table for the `Grapheme_Cluster_Break` property. It assigns grapheme break classes to Unicode code points and ranges, with an explicit default of `Other` for any code point not listed. A consumer uses it as source data for grapheme cluster segmentation, cursor movement, text deletion, regex boundary logic, and any normalization-adjacent logic that must respect user-perceived characters rather than raw code points.

## Important APIs/Data Structures

- Record format: `codepoint` or `start..end ; property # general-category/count/name-comment`.
- Default mapping: `# @missing: 0000..10FFFF; Other`.
- Property classes present in this snapshot: `Other` via `@missing`, plus explicit `Prepend`, `CR`, `LF`, `Control`, `Extend`, `Regional_Indicator`, `SpacingMark`, `L`, `V`, `T`, `LV`, `LVT`, and `ZWJ`.
- Data structure implied for consumers:
  - range table keyed by Unicode scalar interval
  - property enum for grapheme break classes
  - optional compacted trie or generated switch/table for runtime lookup
- Integrity hints embedded in the file:
  - section separators by property class
  - `# Total code points:` summaries after each section
  - terminating `# EOF`

## Control Flow

Typical consumer flow is straightforward and table-driven:

1. Skip comment lines until property metadata is read.
2. Capture the `@missing` rule so unlisted code points resolve to `Other`.
3. Parse each explicit single code point or range and attach the grapheme break class.
4. Build a lookup structure used by text algorithms.
5. During segmentation, map each code point to its grapheme break class and evaluate grapheme boundary rules on the resulting property stream.

The file shape matters because some classes encode rule-critical exceptions rather than broad categories. `CR` and `LF` are isolated into dedicated single-code-point sections, while `Control`, `Extend`, and `ZWJ` are broken out separately. Hangul syllable composition support is represented directly by `L`, `V`, `T`, `LV`, and `LVT`, allowing segmentation code to apply Hangul-specific grapheme rules without consulting a second file at runtime.

## Dependencies

- Depends on Unicode’s UCD text-table conventions: comments with `#`, semicolon-separated value fields, range syntax, and `@missing`.
- Conceptually depends on Unicode versioning, as the header identifies this as `GraphemeBreakProperty-17.0.0.txt` dated 2025-06-30.
- Depends on consumers honoring full Unicode scalar range semantics up to `10FFFF`.
- The comments expose general category tags such as `Cf`, `Mn`, `Mc`, `Lo`, `Cc`, `Cn`, `Zl`, and `Zp`, but those tags are descriptive metadata here, not the primary payload.

## Integration Points

- Static input to any Unicode table generator or parser under `sources/gcc/contrib/unicode`.
- Runtime integration point for grapheme cluster boundary logic after the file has been compiled into tables.
- Implicitly overlaps with Hangul-aware logic because this file already carries `L/V/T/LV/LVT` classes needed by grapheme segmentation.
- Likely paired with other UCD-derived inputs in build pipelines, but this file is self-sufficient for the `Grapheme_Cluster_Break` property itself.

## Risks

- A parser that assumes only BMP code points will fail: the file includes supplementary-plane values such as `1D173..1D17A` and `E01F0..E0FFF`.
- A parser that ignores `@missing` will misclassify the majority of Unicode as undefined instead of `Other`.
- Consumers may incorrectly collapse `CR`, `LF`, and `Control` into one class, which would break grapheme boundary edge cases.
- The file is large and range-heavy; off-by-one handling on inclusive intervals is a primary correctness risk.
- Future Unicode revisions can add new ranges to existing classes, so generators should avoid brittle assumptions about count totals or section sizes.

## Test/Build Signals

- Header identifies Unicode version `17.0.0` and a concrete source date, which is a strong provenance signal.
- Section-level `# Total code points:` lines provide cheap consistency checks when regenerating tables.
- File size is substantial at 1513 lines, which suggests automated parsing/generation rather than manual maintenance.
- `# EOF` is present, useful for truncated-download detection.
- No executable build logic is present in the file itself; validation should be parser-level and table-generation-level rather than unit tests of this artifact alone.
