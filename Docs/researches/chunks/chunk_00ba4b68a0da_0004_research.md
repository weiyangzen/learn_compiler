# Chunk Research: chunk_00ba4b68a0da_0004

Source path: `sources/llvm-project/libcxx/utils/data/unicode/DerivedCoreProperties.txt`
Line range: 9379-12530

## Scope

This chunk is a middle slice of the Unicode 16.0.0 `DerivedCoreProperties.txt` data file vendored under libc++'s Unicode generation inputs. The visible range starts inside the `XID_Continue` derived property at Tamil vowel-sign rows and ends inside the `Grapheme_Base` derived property at Marchen letters.

The chunk is data-only Unicode Character Database content. It contains no executable code, functions, classes, or direct build rules. Its API surface is the semicolon-delimited property rows consumed by libc++ Python table generators and by any validation tooling that parses Unicode property files.

## APIs And Data Defined

- Each data row has the UCD shape `codepoint-or-range ; property # category/count/name`, for example `0BBE..0BBF ; XID_Continue # Mc [2] ...`.
- The visible chunk contains 3,108 property rows.
- Visible property row counts are: 1,180 `XID_Continue` rows, 27 `Default_Ignorable_Code_Point` rows, 411 `Grapheme_Extend` rows, and 1,490 `Grapheme_Base` rows.
- Count annotations in the visible rows sum to 142,061 `XID_Continue` code points, 4,174 `Default_Ignorable_Code_Point` code points, 2,193 `Grapheme_Extend` code points, and 58,890 visible `Grapheme_Base` code points.
- `XID_Continue` in this chunk covers continuation characters from Tamil dependent signs through supplementary-plane identifier characters, including South Asian scripts, Hangul, CJK ideographs, variation selectors, mathematical letters, and many historic scripts. The full property begins before this chunk and its section total is visible at line 10560.
- `Default_Ignorable_Code_Point` is complete within this chunk: its heading starts at line 10564, rows run from line 10583 through 10609, and the section total is at line 10611.
- `Grapheme_Extend` is complete within this chunk: its heading starts at line 10615, rows run from line 10620 through 11030, and the section total is at line 11032.
- `Grapheme_Base` starts at line 11036 and continues beyond this chunk. The visible rows cover ASCII and Latin through many BMP scripts and later supplementary scripts up to `11C72..11C8F ; Grapheme_Base`, but the remaining base ranges are outside the requested range.

## Control Flow

There is no runtime control flow in this file. Control flow exists in consuming tools:

1. A libc++ Unicode generation script opens `utils/data/unicode/DerivedCoreProperties.txt`.
2. It parses non-comment property rows into lower bound, upper bound, and property name records.
3. It filters or compacts records for a target table, such as grapheme segmentation or escaped-output support.
4. Generated C++ headers use compact lookup tables at libc++ runtime.

For this chunk, the most direct consumer is grapheme and format support. `Grapheme_Extend` rows drive whether a code point is treated as an extending grapheme property. `Default_Ignorable_Code_Point` and `XID_Continue` are visible as data in the same file and may be consumed by generic parsers, but this chunk alone does not show a libc++ runtime API using every property present here.

## State And Data Effects

- The chunk itself has no mutable state and performs no I/O.
- Its property rows are source-of-truth input state for generated libc++ Unicode tables.
- The section totals act as integrity state for the property blocks. `XID_Continue`, `Default_Ignorable_Code_Point`, and `Grapheme_Extend` totals are visible here; the `Grapheme_Base` total is outside this chunk.
- The property derivation comments are semantically relevant state. `Default_Ignorable_Code_Point` is documented here as derived from default-ignorable, format, and variation-selector sources with exclusions, and its comment notes interactions with `XID_Continue` and `NFKC_CF` stability.
- `Grapheme_Extend` is documented as generated from `Me + Mn + Other_Grapheme_Extend`.
- `Grapheme_Base` is documented as the complement of control, format, surrogate, private-use, unassigned, line/paragraph separators, and `Grapheme_Extend`, with an explicit caveat about private-use interpretation.

## Dependencies

- The file header identifies this as `DerivedCoreProperties-16.0.0.txt`, dated 2024-05-31, from the Unicode Character Database.
- `sources/llvm-project/libcxx/utils/data/unicode/README.txt` records this file as sourced from Unicode's latest UCD `DerivedCoreProperties.txt`.
- `sources/llvm-project/libcxx/utils/generate_extended_grapheme_cluster_table.py` documents `DerivedCoreProperties.txt` as one of the Unicode data inputs for generating format-related grapheme data.
- `sources/llvm-project/libcxx/utils/generate_indic_conjunct_break_table.py` opens this file directly as `derived_core_path` and parses property lines into compact ranges.
- `sources/llvm-project/libcxx/include/__format/write_escaped.h` consumes generated grapheme-property tables when deciding whether a `Grapheme_Extend=Yes` code point must be escaped after an escaped predecessor.
- The data format depends on UAX #44 conventions: hexadecimal scalar ranges, property names after `;`, comments after `#`, general-category abbreviations, and optional bracketed range counts.

## Risks And Invariants

- Exact Unicode version alignment is an invariant. Regenerating from a different UCD version can change row ranges, code point totals, and generated libc++ tests.
- Parsers must ignore comments and blank lines while preserving the property name and range fields. Treating the general category in the comment as the property would corrupt generated tables.
- This chunk starts inside `XID_Continue`, so chunk-local analysis cannot validate the full `XID_Continue` row set or its total without previous lines.
- This chunk ends inside `Grapheme_Base`, so chunk-local analysis cannot validate the full `Grapheme_Base` row set or its total without following lines.
- `Default_Ignorable_Code_Point` includes reserved ranges such as `2065`, `FFF0..FFF8`, `E0000`, `E0002..E001F`, `E0080..E00FF`, and `E01F0..E0FFF`. Consumers must support unassigned code point ranges, not only named characters.
- Large ranges such as CJK ideograph blocks and variation-selector blocks can dominate counts. Any generator using fixed-width packing or offset compaction must preserve upper-plane values such as `E0100..E01EF`.
- Some code points appear in multiple properties across the file. For example variation selectors are both default-ignorable and grapheme-extending. Consumers must apply property-specific semantics instead of assuming disjoint sets.
- The comment for `Default_Ignorable_Code_Point` explicitly warns that DICP changes can affect `XID_Continue` and normalization case folding stability, so manual edits are high risk.

## Unresolved Cross-Chunk References

- Lines before 9379 contain the beginning of `XID_Continue`, including its derivation comments and earlier code point ranges.
- Lines after 12530 contain the rest of `Grapheme_Base`, including later Marchen rows, Masaram Gondi, CJK, emoji/symbol blocks, and the section total.
- Other derived properties in the same file, such as earlier identifier or math properties and later sections after `Grapheme_Base`, are outside this chunk.
- The generated C++ tables produced from this data are outside the chunk; this report can identify likely consumers but cannot prove generated output deltas without running the generation scripts.
- The upstream Unicode derivation inputs named in comments, including `Other_Default_Ignorable_Code_Point`, `Variation_Selector`, general categories, `Other_Grapheme_Extend`, and private-use policy decisions, are not included in this file chunk.
