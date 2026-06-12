# Chunk Research: chunk_03b67a66b425_0002

Source path: `sources/llvm-project/libcxx/utils/data/unicode/DerivedCoreProperties.txt`  
Line range: 3283-6186

## Scope

This chunk is a Unicode Character Database data slice from `DerivedCoreProperties-16.0.0.txt`, not source code. It contains semicolon-delimited code point ranges, derived property names, general category annotations, optional range counts, and character-name comments. There are no functions, classes, macros, imports, branches, loops, or executable statements.

The range starts in the middle of the `Case_Ignorable` derived property at `A82C ; Case_Ignorable` and continues through complete case-mapping derived-property sections. It ends at the last visible `Changes_When_Casemapped` data range, `1E900..1E943 ; Changes_When_Casemapped`; the adjacent total line and following `ID_Start` header are outside the requested line range.

Visible property coverage:

- Lines 3283-3508: tail of `Case_Ignorable`, 224 visible ranges and 1,414 visible code points; the section total says 2,749 code points, but earlier ranges are in the previous chunk.
- Lines 3512-4132: complete `Changes_When_Lowercased (CWL)`, 614 ranges, 1,460 code points.
- Lines 4136-4772: complete `Changes_When_Uppercased (CWU)`, 630 ranges, 1,552 code points.
- Lines 4776-5411: complete `Changes_When_Titlecased (CWT)`, 629 ranges, 1,479 code points.
- Lines 5415-6047: complete `Changes_When_Casefolded (CWCF)`, 626 ranges, 1,533 code points.
- Lines 6051-6186: complete list of `Changes_When_Casemapped (CWCM)` ranges, 131 ranges, 2,981 code points; the `# Total code points: 2981` line is immediately after the chunk at line 6188.

## APIs And Data Surface

The data surface is the UCD property table format:

- Each data row maps a single code point or inclusive range to one derived property, for example `A82C ; Case_Ignorable`, `0041..005A ; Changes_When_Lowercased`, or `10400..1044F ; Changes_When_Casemapped`.
- The property after the semicolon is the stable property identifier consumed by parsers. In this chunk those identifiers are `Case_Ignorable`, `Changes_When_Lowercased`, `Changes_When_Uppercased`, `Changes_When_Titlecased`, `Changes_When_Casefolded`, and `Changes_When_Casemapped`.
- The text after `#` is annotation data: general category such as `L&`, `Mn`, `Lm`, `Cf`, `Nl`, or `So`, optional bracketed range size, and human-readable character names. Parsers should treat these comments as explanatory, not as the primary property contract.
- The case-change sections include Unicode definition comments tying the properties to normalized forms and default case algorithms: `toLowercase(toNFD(X))`, `toUppercase(toNFD(X))`, `toTitlecase(toNFD(X))`, `toCasefold(toNFD(X))`, and the `CWCM = CWL or CWT or CWU` relationship.

The chunk is heavily dominated by cased letters in the `Changes_When_*` properties. Special non-`L&` rows include `0345` combining Greek ypogegrammeni (`Mn`), Roman numerals (`Nl`), and circled Latin letters (`So`). The visible `Case_Ignorable` tail is more varied, mostly nonspacing marks (`Mn`) plus modifier letters (`Lm`), format controls (`Cf`), punctuation (`Po`), and modifier symbols (`Sk`).

## Control Flow

There is no runtime control flow in this chunk. The operational flow is data ingestion:

1. A Unicode data consumer reads `DerivedCoreProperties.txt` as UTF-8 text.
2. It skips comment and separator lines, then parses code point ranges and the property field after the semicolon.
3. It expands, compacts, or indexes the ranges into generated lookup tables or runtime property sets.
4. Case algorithms, identifier algorithms, or grapheme/formatting helpers query those generated property sets.

Within this slice, the only implied dependency between visible properties is semantic: `Changes_When_Casemapped` is defined by the file comments as the union of `Changes_When_Lowercased`, `Changes_When_Titlecased`, and `Changes_When_Uppercased`. The file itself does not enforce that relationship procedurally.

## State And Data Effects

- The chunk defines immutable Unicode versioned data. It has no mutable state and performs no I/O by itself.
- Consumers may turn these ranges into generated C++ tables, Python structures, bitsets, interval lists, or test data.
- The visible case-change properties affect decisions such as whether a character is stable under lowercase, uppercase, titlecase, casefold, or any case mapping after NFD normalization.
- The visible `Case_Ignorable` tail affects algorithms that skip marks, format controls, modifier letters, and selected punctuation/symbols while applying context-sensitive casing rules.
- Ordering is part of the expected UCD shape: ranges are sorted within each property section, with section headers and totals separating properties. A consumer that assumes sorted input or section-local accumulation depends on that shape remaining intact.

## Dependencies

- The file header identifies this as Unicode 16.0.0 UCD data dated 2024-05-31 and points to UAX #44 for the data-file format.
- The property semantics depend on the Unicode Standard default case algorithms, especially Section 3.13 definitions D139-D143 as referenced by the section comments.
- `sources/llvm-project/libcxx/utils/data/unicode/README.txt` lists `DerivedCoreProperties.txt` as a vendored Unicode data file fetched from the UCD.
- In this libc++ utility tree, `generate_indic_conjunct_break_table.py` reads `DerivedCoreProperties.txt`, but it targets `InCB` records that occur later in the file, not the properties visible in this chunk.
- `generate_extended_grapheme_cluster_table.py` documents `DerivedCoreProperties.txt` among its Unicode inputs, although the visible implementation in this checkout reads grapheme-break and emoji data directly. This chunk should still be treated as shared vendored Unicode data because update scripts may parse other properties in other revisions.

## Risks And Invariants

- Manual edits are high risk because these rows are normative versioned Unicode data. Changing a range or property name can silently corrupt case behavior in generated tables.
- The chunk starts mid-`Case_Ignorable`; validating the full 2,749-code-point total requires the previous chunk.
- The chunk ends before the `Changes_When_Casemapped` total line. A section parser that requires seeing the total before accepting a property section needs the next line outside this range.
- The `Changes_When_Casemapped` section should equal the union of lower/title/upper change sets. That invariant crosses the complete sections in this chunk, but the file does not encode it mechanically.
- Comments include useful counts and names, but robust parsers should rely on the code point range and semicolon property field. Character names can contain spaces and punctuation and should not be used as delimiters.
- Some ranges have compatibility or normalization-sensitive behavior, such as `0345`, Roman numerals, circled Latin letters, ligatures, Cherokee casing, and supplementary-plane scripts. Simplifying the data to ASCII or BMP-only assumptions would lose required Unicode behavior.
- The visible `Case_Ignorable` rows overlap conceptually with combining-mark and format-control data used by other Unicode algorithms. Consumers must not assume `Case_Ignorable` is equivalent to a single general category.

## Unresolved Cross-Chunk References

- Lines before 3283 contain the `Case_Ignorable` header, definition comments, and earlier ranges from ASCII through earlier scripts.
- Line 6188 contains the `Changes_When_Casemapped` total, and line 6192 begins `ID_Start`; both are adjacent but outside this requested chunk.
- Later `ID_Start`, `ID_Continue`, `XID_Start`, `XID_Continue`, and `InCB` sections are outside the range and are needed to understand identifier and Indic-conjunct consumers of the same file.
- The actual generated C++ tables or runtime uses of these case properties are not visible in this data chunk; downstream generators or consumers determine whether these particular properties are emitted into libc++ artifacts.
- Unicode derivation inputs such as `UnicodeData.txt`, case mapping data, normalization data, and `SpecialCasing.txt` are not present here, so this chunk records the resulting derived properties but not the derivation process.
