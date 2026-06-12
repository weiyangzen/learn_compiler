# Research: sources/gcc/contrib/unicode/NameAliases.txt

## Purpose

This file defines formal Unicode name aliases for characters. Unlike informative alias material, this file contributes to the formal Unicode character namespace. It exists to capture corrected names, control-code labels, alternate labels, historical figments, and abbreviations that software may need for matching, display, parser compatibility, or collision avoidance with character names and named sequences.

## Important APIs/Data Structures

- Record format is explicitly documented in-file:
  - first field: code point
  - second field: alias string
  - third field: alias type
- Multiple lines may exist for the same code point, so the natural data structure is:
  - map from code point to list of alias records
  - alias record fields: `code_point`, `alias`, `type`
- Alias classes defined and exercised in this snapshot:
  - `correction`
  - `control`
  - `alternate`
  - `figment`
  - `abbreviation`
- Concrete distribution in this snapshot:
  - `abbreviation`: 354
  - `control`: 84
  - `correction`: 39
  - `figment`: 3
  - `alternate`: 1
- Important semantic rule stated in comments: comparisons of type labels should ignore case.

## Control Flow

A consumer typically:

1. Skips comments and reads the documented three-field format.
2. Parses each non-comment line as `codepoint;alias;type`.
3. Appends aliases to a per-code-point list instead of assuming uniqueness.
4. Preserves or normalizes type labels case-insensitively.
5. Exposes the resulting table to name resolution, diagnostics, regex naming features, or Unicode metadata generation.

The control flow is list-oriented rather than interval-oriented. Unlike the other two files, this one is not a range table. Repeated code points are intentional and common, especially for control characters that have multiple full-word labels and short abbreviations. The file also mixes normative corrections with compatibility-oriented labels such as abbreviations for controls, spaces, and variation selectors.

## Dependencies

- Depends on UCD metadata conventions but uses a simpler semicolon-separated flat-record format than range property tables.
- Version header identifies the source as `NameAliases-17.0.0.txt` dated 2025-04-23.
- Depends on consumers treating alias strings as authoritative Unicode namespace entries, not as comments.
- Depends on support for repeated keys, ASCII punctuation in alias text, and supplementary-plane code points such as the variation-selector aliases in the `E0100` range.

## Integration Points

- Static metadata input for Unicode name lookup tables or generated compiler/runtime character databases.
- Useful for parsers, diagnostics, regex engines, or developer tooling that accept control-code abbreviations like `NUL`, `CR`, `LF`, `ZWJ`, `NBSP`, or variation-selector shorthands.
- Integrates with other Unicode name sources by adding alias records rather than replacing primary character names.
- Sits alongside other UCD-derived inputs under `sources/gcc/contrib/unicode`, but its consumer interface is distinct: name resolution rather than property lookup.

## Risks

- The same code point appears multiple times; a map keyed to a single alias will silently drop data.
- A parser that assumes all aliases are abbreviations or control names will mishandle corrections and the one `alternate` alias (`FEFF;BYTE ORDER MARK;alternate`).
- Type handling must be case-insensitive per the file comments; strict case-sensitive comparisons would be non-conformant.
- Some aliases exist to prevent namespace collisions or preserve historical practice, including `figment` entries. Consumers that expose aliases without type context may blur normative and legacy meanings.
- Future Unicode revisions can add aliases or new repeated-code-point patterns, so code should not assume the current distribution of alias types is stable.

## Test/Build Signals

- The file self-documents its grammar and semantic constraints, which provides strong parser-test fixtures directly from the source.
- At 579 lines, it is small enough for golden-file parsing tests.
- The current snapshot exercises all five alias classes, which is valuable coverage for test cases.
- Repeated-code-point examples are abundant at the start of the file and should be part of parser verification.
- No executable build logic is embedded here; useful validation is to confirm record counts by type, verify duplicate-key preservation, and ensure supplementary-plane aliases parse correctly.
