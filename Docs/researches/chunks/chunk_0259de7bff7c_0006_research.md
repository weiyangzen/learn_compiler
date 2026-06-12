# Chunk Research: chunk_0259de7bff7c_0006

Source path: `sources/gcc/contrib/unicode/DerivedNormalizationProps.txt`
Line range: 15694-16368

## Scope

This chunk is the tail of the Unicode Character Database `DerivedNormalizationProps.txt` table for the `Changes_When_NFKC_Casefolded` derived property. Every data record in the range assigns one code point or code point range to `Changes_When_NFKC_Casefolded`; the chunk then ends the property with `# Total code points: 10583` and closes the file with `# EOF`.

The visible records begin at `1E04` (`LATIN CAPITAL LETTER B WITH DOT BELOW`) and end at `E01F0..E0FFF` (`<reserved-E01F0>..<reserved-E0FFF>`). Within this chunk there are 671 semicolon-delimited data records covering 9,785 code points. The full-property total printed at line 16366 is 10,583 code points, so the remaining 798 code points belong to earlier lines of the same property outside this chunk.

## APIs And Data Contract

There are no executable APIs in this chunk. The exposed contract is the UCD text data format consumed by Unicode table generators:

- Field 1 is a scalar value or inclusive hexadecimal scalar range, for example `1E9A..1E9B`, `FF10..FF19`, or `2F800..2FA1D`.
- Field 2 is always `Changes_When_NFKC_Casefolded`.
- The trailing comment records the general category abbreviation and, for ranges, a bracketed code point count plus descriptive character-name bounds.
- Blank lines and `#` comments are metadata, not property records.

The property entries mark characters that change under NFKC case folding. In this chunk those include Latin, Greek, modifier, compatibility punctuation, superscript/subscript, letterlike symbols, CJK compatibility, Arabic presentation/mathematical forms, fullwidth and halfwidth forms, mathematical alphanumeric symbols, tag characters, variation selectors, and reserved ranges.

## Control Flow

The file itself has no runtime control flow. Downstream consumers should parse the range from the first field, confirm or use the property token from the second field, and add every scalar in the inclusive range to the `Changes_When_NFKC_Casefolded` set.

The chunk is ordered by increasing code point. Consumers that generate compressed lookup tables can preserve range order and merge only where adjacent ranges have the same property and compatible metadata needs. Comment categories are informative and should not drive membership, because the authoritative field is the property token before `#`.

The final control marker is `# EOF`; there is no following data section after this chunk. The `# Total code points: 10583` line validates the entire `Changes_When_NFKC_Casefolded` property section, not this chunk alone.

## State

The persistent state represented here is membership in one derived Unicode property set. Important visible state groupings include:

- `L&`: 1,941 code points in this chunk, dominated by uppercase or styled letters that fold or normalize to other forms.
- `Lo`: 2,124 code points, including Arabic presentation/mathematical ranges and the 542-code-point CJK compatibility ideograph range `2F800..2FA1D`.
- `Cn`: 3,769 reserved code points, mostly the terminal reserved ranges under `E0000..E0FFF`.
- `So`: 936 symbol code points, including enclosed, squared, musical, and outlined compatibility symbols.
- Other visible categories include `Cf`, `Lm`, `Mn`, `Nd`, `No`, `Po`, `Sm`, `Sc`, separators, brackets, dashes, and connector punctuation.

The chunk also contains default-ignorable or format-oriented ranges such as `200B..200F`, `202A..202E`, `2060..206F`, `FEFF`, tag characters, and variation selectors. These are relevant because NFKC casefolding includes removal of default-ignorable code points in the wider property definition.

## Dependencies

This chunk depends on the surrounding `DerivedNormalizationProps.txt` schema and the earlier property header for semantic meaning. The actual mapping behavior is defined by the earlier `NFKC_Casefold` data and by Unicode normalization/case-folding rules, not by this tail table alone.

Consumers depend on a Unicode data parser that understands:

- Hexadecimal code point ranges with `..`.
- Semicolon-separated property fields.
- Comments beginning with `#`.
- General category abbreviations in comments when used for diagnostics or generated comments.
- Supplementary-plane scalar values up to `E0FFF` in this chunk.

The source file version and generation metadata are outside this line range, so any consumer needing exact Unicode version provenance must read the file header elsewhere.

## Risks And Edge Cases

Reserved `Cn` ranges are explicitly present in this property tail. A parser that filters out unassigned code points before applying derived properties would silently lose intended membership for ranges such as `E0000`, `E0002..E001F`, `E0080..E00FF`, and `E01F0..E0FFF`.

Several records represent compatibility forms that normalize to ASCII or base-script forms, including fullwidth ASCII punctuation/digits/letters, superscripts/subscripts, enclosed alphanumerics, mathematical alphabets, and Arabic presentation forms. Identifier or loose-matching code that treats this table as simple lowercasing would miss compatibility decomposition and default-ignorable removal behavior.

The table has many large ranges. Expanding every scalar eagerly is simple but may be wasteful; generated compilers or libraries usually prefer range tables or interval search. Conversely, range parsing bugs are high impact here because large entries such as `1D552..1D6A5`, `2F800..2FA1D`, and `E01F0..E0FFF` account for thousands of scalars.

The comments include category labels and counts but should be treated as non-authoritative. A generator that parses category/count text instead of the code point field and property field is vulnerable to comment formatting changes.

## Unresolved Cross-Chunk References

The chunk starts in the middle of the `Changes_When_NFKC_Casefolded` section. Earlier chunks contain the property heading, the definition of the abbreviation `CWKCF`, the section introduction, and records from `0041` through `1E02`.

The actual replacement strings for changed code points are not visible here. They must be resolved from the earlier `NFKC_Casefold` mapping section or from the Unicode normalization/case-folding algorithms.

The file ends in this chunk, so there is no unresolved following section. The only trailing metadata is the full-property total and `# EOF`.
