# Chunk Research: chunk_ee40ce57a779_0003

Source path: `sources/gcc/contrib/unicode/DerivedCoreProperties.txt`
Line range: 6205-9376

## Scope

This chunk is generated Unicode Character Database data from `DerivedCoreProperties-17.0.0.txt`, not executable compiler logic. It contains semicolon-delimited code point range records grouped by derived property. Each data record has the form `codepoint[..codepoint] ; Property # General_Category [count] Character name[..name]`.

The requested range crosses several property sections:

- Lines 6205-6251: tail of `Changes_When_Casemapped`, ending the section with `# Total code points: 3037`.
- Lines 6255-7041: complete `ID_Start` section, with 776 visible range records and `# Total code points: 145916`.
- Lines 7045-8474: complete `ID_Continue` section, with 1418 visible range records and `# Total code points: 149240`.
- Lines 8478-9265: complete `XID_Start` section, with 779 visible range records and `# Total code points: 145893`.
- Lines 9269-9376: beginning of `XID_Continue`, with 101 visible range records covering 2023 code points through `093B`; the section continues after this chunk.

## APIs and Data Format

No functions, classes, macros, or exported symbols are defined in this chunk. The effective API is the stable Unicode data-file format consumed by generator scripts and tools.

Visible properties:

- `Changes_When_Casemapped`: the chunk only includes the high-code-point tail, from `2C00..2C70` through `1E900..1E943`. These entries mark characters whose value changes under Unicode case mapping. The visible tail includes Glagolitic, Coptic, Georgian, Cyrillic, Latin extended, Cherokee, fullwidth Latin, Deseret, Osage, Vithkuqi, Old Hungarian, Garay, Warang Citi, Medefaidrin, Beria Erfe, and Adlam ranges.
- `ID_Start`: declares characters that can start an identifier. Its header says it is generated from `Lu + Ll + Lt + Lm + Lo + Nl`, plus `Other_ID_Start`, minus `Pattern_Syntax` and `Pattern_White_Space`. The data starts at ASCII letters and runs through modern high-plane ranges, including CJK unified ideograph blocks up to `31350..33479`.
- `ID_Continue`: declares characters that can continue an identifier. Its header says it is generated from `ID_Start`, plus `Mn + Mc + Nd + Pc`, plus `Other_ID_Continue`, minus `Pattern_Syntax` and `Pattern_White_Space`. Compared with `ID_Start`, it adds digits, combining marks, connector punctuation such as low line, and other continuation-only characters.
- `XID_Start`: normalized identifier-start data derived from `ID_Start` for NFKx closure, as described by the section comments referencing UAX #15 and UAX #31. It does not remove non-NFKx characters; it ensures identifier validity is preserved after normalization.
- `XID_Continue`: normalized identifier-continue data derived from modified `ID_Continue` for NFKx closure. Only the first part is visible in this chunk, from ASCII digits and letters through early Devanagari vowel-sign records.

## Control Flow

There is no runtime control flow. Consumers process this file linearly:

1. Ignore comments, blank lines, and separator lines.
2. Parse a hexadecimal scalar value or inclusive range.
3. Parse the property name after `;`.
4. Apply the range to a table, bitset, interval list, or generated source representation for that property.

Section order matters to simple streaming readers only insofar as each line carries its own property name. The visible records are sorted by code point within each property section. `ID_Start`, `ID_Continue`, and `XID_Start` are complete sections in this chunk, but `Changes_When_Casemapped` begins before the chunk and `XID_Continue` continues after it.

## State and Invariants

All state is declarative, immutable Unicode property state.

- Ranges are inclusive. A single code point line is equivalent to a one-element range.
- The bracketed count in comments is informational but should match the inclusive range length when present.
- Total-code-point comments are section-level checksums for the full property section, not per-chunk totals.
- `ID_Continue` depends conceptually on `ID_Start`, so edits to `ID_Start` without regenerated `ID_Continue` would make the file internally inconsistent.
- `XID_Start` and `XID_Continue` are normalization-closure variants; consumers that implement language identifier rules usually want the `XID_*` properties rather than raw `ID_*`.
- This file is Unicode 17.0.0 data, dated 2025-07-30 in the file header. Generated downstream tables must stay in sync with that Unicode version.

## Dependencies

Visible textual dependencies include Unicode Standard Annex references:

- UAX #31 for identifier syntax and the meaning of `ID_Start`, `ID_Continue`, `XID_Start`, and `XID_Continue`.
- UAX #15 for the NFKx normalization-closure notes on `XID_Start` and `XID_Continue`.
- Other UCD inputs named in section formulas: general categories `Lu`, `Ll`, `Lt`, `Lm`, `Lo`, `Nl`, `Mn`, `Mc`, `Nd`, `Pc`, plus `Other_ID_Start`, `Other_ID_Continue`, `Pattern_Syntax`, and `Pattern_White_Space`.

Repository consumers visible outside this chunk include:

- `sources/gcc/libcpp/makeucnid.cc`, whose `read_derivedcore` parser reads `DerivedCoreProperties.txt` and uses only `XID_Start` and `XID_Continue` records to set C++23 identifier flags for non-ASCII code points.
- `sources/gcc/contrib/unicode/gen_libstdcxx_unicode_data.py`, which reads `DerivedCoreProperties.txt` for `InCB` records; those records are outside this chunk.
- `sources/gcc/contrib/unicode/from_glibc/unicode_utils.py`, which parses the file into a per-code-point property dictionary and can use properties such as case-related derived properties.

## Risks

- Treating the chunk as standalone data would be wrong: it starts inside `Changes_When_Casemapped` and ends inside `XID_Continue`.
- A parser that assumes only one property per chunk or only complete sections would mishandle this range.
- Downstream GCC identifier behavior depends on exact `XID_Start` and `XID_Continue` ranges. Dropping or shifting a range can allow invalid identifiers or reject valid Unicode identifiers.
- `libcpp/makeucnid.cc` skips code points below `0x80` before setting flags, so ASCII records in the `XID_*` sections are intentionally present in the Unicode data but may be ignored by that specific consumer.
- The line comments include names, general categories, and counts. They are not needed by many parsers, but changing them can still break scripts that expect the standard UCD text format or use comments for validation.
- The file includes very large CJK ranges. Expanding them naively into individual code points can be memory-expensive unless the consumer is designed for it.

## Unresolved Cross-Chunk References

- The beginning and formula header for `Changes_When_Casemapped` are before line 6205.
- The remainder and total-code-point line for `XID_Continue` are after line 9376.
- The `Other_ID_Start`, `Other_ID_Continue`, `Pattern_Syntax`, and `Pattern_White_Space` source properties named in the formulas come from other UCD data sections or files, not from this chunk alone.
- Runtime use of the generated identifier tables is outside this data file; this chunk only supplies source ranges for later table generation.
