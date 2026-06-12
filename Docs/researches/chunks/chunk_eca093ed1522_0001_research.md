# Chunk Research: chunk_eca093ed1522_0001

Source path: `sources/llvm-project/libcxx/utils/data/unicode/DerivedCoreProperties.txt`  
Line range: 1-3282

## Scope

This chunk is the opening segment of the Unicode Character Database file `DerivedCoreProperties-16.0.0.txt`, dated 2024-05-31. It contains the file header, license/documentation comments, five complete derived-property sections, and the beginning of a sixth:

- `Math`, lines 12-257, complete, 241 ranges, 2312 total code points.
- `Alphabetic`, lines 261-1444, complete, 1179 ranges, 142759 total code points.
- `Lowercase`, lines 1448-2142, complete, 690 ranges, 2569 total code points.
- `Uppercase`, lines 2146-2806, complete, 656 ranges, 1978 total code points.
- `Cased`, lines 2810-2991, complete, 176 ranges, 4578 total code points.
- `Case_Ignorable`, lines 2995-3282, partial in this chunk, 282 visible ranges before the chunk ends at `A825..A826`.

The file is data, not executable code. Its behavioral contract is the UCD text format consumed by Unicode data-generation scripts: comment-prefixed metadata and section headers, followed by sorted code point ranges of the form `lower[..upper] ; property # general_category [count] character name`.

## APIs And Data Contract

The effective API exposed by this chunk is a stable plain-text property table:

- Comment lines begin with `#` and include file version, date, Unicode terms URL, UAX #44 documentation URL, section delimiters, property headers, derivation notes, and total-code-point summaries.
- Data records begin with uppercase hexadecimal scalar values. Ranges use `..`; singleton records omit the upper bound.
- The field before `#` is the binary derived property name, such as `Math`, `Alphabetic`, `Lowercase`, `Uppercase`, `Cased`, or `Case_Ignorable`.
- The first token after `#` is the General_Category abbreviation or aggregate category visible for the range, for example `L&`, `Lo`, `Lm`, `Mn`, `Mc`, `Sm`, `So`, `Cf`, `Sk`, `Po`, `Pi`, `Pf`, `Me`, `Nd`, `Nl`, `Ps`, and `Pe`.
- Bracketed counts are explanatory and redundant with the explicit code point ranges. Robust parsers should compute ranges from the hexadecimal bounds, not from the comment count.

The complete sections are derived from Unicode-level definitions recorded in the section comments:

- `Math` is generated from `Sm + Other_Math`.
- `Alphabetic` is generated from `Uppercase + Lowercase + Lt + Lm + Lo + Nl + Other_Alphabetic`.
- `Lowercase` is generated from `Ll + Other_Lowercase`.
- `Uppercase` is generated from `Lu + Other_Uppercase`.
- `Cased` follows Unicode Standard Definition D135: `Lowercase`, `Uppercase`, or General_Category `Titlecase_Letter`.
- `Case_Ignorable` follows Unicode Standard Definition D136: selected word-break classes plus `Mn`, `Me`, `Cf`, `Lm`, or `Sk`.

## Control Flow

There is no runtime control flow inside this file. The relevant processing flow is imposed by consumers:

1. Open `DerivedCoreProperties.txt` as UTF-8.
2. Ignore blank lines and comments except when preserving metadata or section boundaries.
3. Parse range records into lower bound, optional upper bound, property name, and optional diagnostic comment fields.
4. Group or filter by property name.
5. Compact, validate, or emit ranges into generated C++ tables.

Within this chunk, ranges are sorted ascending inside each property section. Consumers that stream through the file can treat `# Derived Property:` headers as state changes, and `# Total code points:` as a validation marker for complete sections. The chunk boundary occurs in the middle of `Case_Ignorable`, so a streaming parser must carry that property state into the next chunk and must not treat line 3282 as a section terminator.

## State

The persistent state represented by this chunk is Unicode 16.0.0 derived-property membership for code points. No mutable program state is present, but downstream generation relies on several implicit invariants:

- Version state: the entire file is tied to Unicode 16.0.0. Mixing this chunk with Unicode data files from another version can produce inconsistent generated tables.
- Section state: each `# Derived Property:` header sets the property for following data lines until the next property header.
- Range state: data lines may be singleton scalars or inclusive ranges, including high-plane values above `FFFF`.
- Validation state: complete sections include `# Total code points:` lines. The partial `Case_Ignorable` section visible here does not include its total in this chunk.

Visible category composition by range count:

- `Math`: mostly `Sm`, mathematical alphabets (`L&`, `Lo`), symbols (`So`), brackets (`Ps`/`Pe`), and a small number of marks, digits, punctuation, and format characters.
- `Alphabetic`: dominated by `Lo`, `Mn`, `Mc`, `L&`, and `Lm`, with smaller `Nl` and `So` coverage.
- `Lowercase`: overwhelmingly `L&`, plus selected `Lm`, `Lo`, `Mn`, `Nl`, and `So` entries.
- `Uppercase`: overwhelmingly `L&`, plus one `Nl` range and three symbol-style uppercase enclosed-letter ranges.
- `Cased`: combines lowercase and uppercase coverage, plus titlecase-derived and compatibility-style ranges.
- `Case_Ignorable`, visible portion: `Mn`, `Lm`, `Sk`, `Cf`, `Me`, and punctuation ranges that match the D136 definition.

## Dependencies

Primary upstream dependencies:

- Unicode Character Database `DerivedCoreProperties.txt`.
- Unicode terms of use and UAX #44 documentation referenced by the file header.
- Other UCD properties from which these derived properties are generated, including General_Category, Other_Math, Other_Alphabetic, Other_Lowercase, Other_Uppercase, Word_Break, and titlecase-letter data.

Local repository dependencies observed by search:

- `sources/llvm-project/libcxx/utils/data/unicode/README.txt` lists `DerivedCoreProperties.txt` as one of the downloaded Unicode inputs.
- `sources/llvm-project/libcxx/utils/generate_indic_conjunct_break_table.py` opens this file and parses only lines matching `; InCB; ...`. None of lines 1-3282 match that pattern, so this chunk is skipped by that generator.
- `sources/llvm-project/libcxx/utils/generate_extended_grapheme_cluster_table.py` mentions `DerivedCoreProperties.txt` in comments/docstrings, but the visible implementation opens `GraphemeBreakProperty.txt` and `emoji-data.txt`, not this file.
- Generated headers under `sources/llvm-project/libcxx/include/__format/` cite Unicode data sources, but no direct consumer of `Math`, `Alphabetic`, `Lowercase`, `Uppercase`, `Cased`, or early `Case_Ignorable` was visible in the searched libc++ paths.

## Risks

- Chunk boundary risk: line 3282 cuts off the `Case_Ignorable` section before its total and remaining ranges. Any merged report or parser summary must combine later chunks before validating `Case_Ignorable`.
- Parser specificity risk: consumers expecting only one property family can silently ignore most of this chunk, as the Indic generator does with its `; InCB;` regex. That is safe for that generator but risky if mistaken for full-file validation.
- Unicode-version drift risk: the file header says 16.0.0 while local generator comments use `latest` URLs. Regenerating from a newer upstream URL without updating all peer data files can change code point membership and generated C++ tables.
- Comment-field dependency risk: names, bracketed counts, and category annotations live after `#`. A parser that depends on spacing or names rather than semicolon-separated fields will be brittle.
- High-plane range risk: sections include values above the BMP, such as mathematical alphanumeric symbols, CJK extensions, Egyptian hieroglyphs, and other supplementary-plane scripts. Consumers must store code points in types wide enough for at least `0x10FFFF`.
- Non-obvious membership risk: several properties intentionally include categories that may surprise simple assumptions, such as `Alphabetic` containing marks and number letters, `Uppercase` containing enclosed-letter symbols, and `Math` containing letters and combining marks.

## Unresolved Cross-Chunk References

- The remainder of `Case_Ignorable` starts at line 3283 with `A82C ; Case_Ignorable` and continues in the next chunk. Its total count and full category coverage are unresolved here.
- Later derived properties in the same file are outside this chunk. They may include data directly consumed by libc++ generators, especially `InCB` records for Indic conjunct break generation.
- Full-file integrity checks, including total-code-point validation for `Case_Ignorable` and any later sections, require later chunks.
- Any final per-file report should reconcile this chunk's early property sections with later sections that may overlap code point ranges under different property names.
