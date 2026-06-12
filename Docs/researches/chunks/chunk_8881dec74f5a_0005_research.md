# Chunk Research: chunk_8881dec74f5a_0005

Source path: `sources/llvm-project/libcxx/utils/data/unicode/DerivedCoreProperties.txt`
Line range: 12531-13362

## Scope

This chunk is a Unicode Character Database data slice, not executable source. It contains property-range records and section metadata from the tail of `DerivedCoreProperties.txt`.

The requested range starts in the middle of the `Grapheme_Base` section at `11CA9 ; Grapheme_Base` and runs through the physical end of the file. Within the range, the visible records are:

- 283 `Grapheme_Base` range lines, from Marchen combining spacing marks through high CJK unified ideograph ranges.
- The full visible `Grapheme_Link (deprecated)` section, 64 range lines representing 69 code points.
- The `Indic_Conjunct_Break` section preamble, including the `@missing` rule that all unlisted code points have `InCB; None`.
- The complete visible `InCB; Linker` subsection, 6 code points.
- The complete visible `InCB; Consonant` subsection, 26 range lines representing 240 code points.
- The complete visible `InCB; Extend` subsection, 407 range lines representing 2192 code points, followed by `# EOF`.

## APIs And Data Defined

There are no functions, classes, macros, declarations, or runtime APIs. The data API is the stable UCD text format:

- Code point or range in uppercase hex, for example `11CA9` or `20000..2A6DF`.
- Semicolon-separated property name, for example `Grapheme_Base`, `Grapheme_Link`, or `InCB; Extend`.
- Comment payload after `#` containing general category, optional range count, and character-name span.
- Section comments and total-code-point comments that delimit derived properties.

The `InCB` records are the most directly visible libc++ input API in this chunk. `sources/llvm-project/libcxx/utils/generate_indic_conjunct_break_table.py` matches only lines shaped like `hex[..hex] ; InCB; <prop>` and extracts `lower`, `upper`, and `prop`. In this chunk, that yields the `Linker`, `Consonant`, and `Extend` values used to generate libc++'s Indic conjunct break lookup table.

The `Grapheme_Base` and `Grapheme_Link` records are data definitions in the UCD file, but the visible libc++ Indic generator ignores them because its regex requires `InCB;`. Other Unicode tooling could parse these sections by property name.

## Control Flow

The file has no direct control flow. Control flow is imposed by consumers that stream over the text line by line:

1. Ignore blank lines and comments unless section metadata is needed.
2. Match property records by semicolon-delimited property fields.
3. Convert single code points and `lower..upper` ranges from hex to integers.
4. Assign the parsed property to each range, optionally compacting adjacent ranges with the same property.
5. Apply section-level defaults such as `# @missing: 0000..10FFFF; InCB; None`.

For `generate_indic_conjunct_break_table.py`, the effective control flow is even narrower: every line in this chunk before line 12906 is ignored except as comments/text, then all `InCB; Linker`, `InCB; Consonant`, and `InCB; Extend` records are parsed until EOF. The generator later compacts ranges and emits a binary-search table for C++ formatting internals.

## State And Data Effects

This chunk does not mutate repository state or program state at runtime. Its state is declarative Unicode classification data.

The visible `Grapheme_Base` tail marks spacing marks, letters, digits, punctuation, symbols, numbers, and large ideograph blocks as base characters for grapheme handling. The high-volume state is dominated by CJK ranges, including `20000..2A6DF`, `2A700..2B739`, `2B820..2CEA1`, `2CEB0..2EBE0`, `30000..3134A`, and `31350..323AF`.

The `Grapheme_Link` section is explicitly deprecated and generated from `Canonical_Combining_Class=Virama`; comments instruct consumers to use canonical combining class directly instead. Its records still classify virama/linking marks across Indic and related scripts.

The `Indic_Conjunct_Break` state defines three explicit non-`None` values in this chunk:

- `Linker`: six virama code points for Devanagari, Bengali, Gujarati, Oriya, Telugu, and Malayalam.
- `Consonant`: consonant ranges for Devanagari, Bengali, Gujarati, Oriya, Telugu, and Malayalam.
- `Extend`: combining marks, spacing marks, enclosing marks, joiners, variation selectors, emoji modifiers, tags, and script-specific marks from `0300..036F` through `E0100..E01EF`.

All other code points inherit `InCB; None` from the visible `@missing` rule.

## Dependencies

- The data format is the Unicode Character Database `DerivedCoreProperties.txt` format. Section names, totals, range syntax, and comments are upstream data conventions.
- `sources/llvm-project/libcxx/utils/generate_indic_conjunct_break_table.py` depends on this file for `InCB` data and recognizes only `InCB` records using its line regex.
- The generated table emitted by that script depends on `<__algorithm/upper_bound.h>`, `<__config>`, `<__cstddef/ptrdiff_t.h>`, `<__iterator/access.h>`, and `<cstdint>` in its C++ output, but those are generated-consumer dependencies rather than dependencies of this text chunk.
- The `Indic_Conjunct_Break` comments reference UAX #44 derivation from `Grapheme_Cluster_Break`, `Indic_Syllabic_Category`, `Canonical_Combining_Class`, and `Script` properties.
- Neighboring chunks contain the earlier `Grapheme_Base` section header and the earlier `Grapheme_Base` ranges from lower code points through `11C72..11C8F`.

## Risks And Invariants

- Section boundaries are significant. This chunk starts inside `Grapheme_Base`; a chunk-local parser that assumes the first property header is present would misclassify or drop lines 12531-12815.
- `Grapheme_Link` is deprecated. New consumers should not treat it as the authoritative conjunct-linking property when the file itself says to use canonical combining class directly.
- `InCB` parsing must distinguish `InCB; Linker`, `InCB; Consonant`, and `InCB; Extend` from ordinary derived properties. Splitting only on the first semicolon would lose the second-level `InCB` value.
- The `@missing` rule is essential for lookup correctness: absence from the explicit `InCB` records means `None`, not an unknown value or parse failure.
- The visible generated totals are useful integrity checks: `Grapheme_Base` total is 152730 for the whole section, `Grapheme_Link` total is 69, `InCB; Linker` total is 6, `InCB; Consonant` total is 240, and `InCB; Extend` total is 2192.
- Some ranges are large enough to exceed compact table encodings that store range size in small bit fields. The local Indic generator comments note a 512-element range-size limit and split larger generated entries; this matters for `InCB; Extend` ranges such as tag and variation-selector blocks if table encoding changes.
- Comments include character names and category/count annotations but should not be the source of truth for range bounds. Consumers should parse the pre-comment fields.

## Unresolved Cross-Chunk References

- The start of the `Grapheme_Base` section, including its header and earlier ranges, is outside this chunk. The chunk-local first line `11CA9 ; Grapheme_Base` has no visible section declaration.
- The derivation inputs named in the `Indic_Conjunct_Break` comments, especially Grapheme Cluster Break, Indic Syllabic Category, Canonical Combining Class, and Script data, are not present in this file slice.
- The code that consumes `Grapheme_Base` and `Grapheme_Link` properties, if any in this repository, is not visible in this chunk. Only the `InCB` generator dependency is directly identifiable from local searches.
- The generated output table produced from these `InCB` records is outside this data file; validating the final C++ lookup requires inspecting the generated header and tests in other chunks/files.
