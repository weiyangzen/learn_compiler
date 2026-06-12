# Research: sources/gcc/contrib/unicode/EastAsianWidth.txt

## Purpose

This file is a normative Unicode Character Database contribution that assigns the `East_Asian_Width` property to Unicode code points and ranges. Inside the GCC tree it functions as source data for Unicode-aware generation or validation scripts under `contrib/unicode`, not as executable logic. Its practical role is to let downstream tooling classify characters as ambiguous, fullwidth, halfwidth, neutral, narrow, or wide when generating compiler tables or validating Unicode-related behavior.

## Important APIs/Data Structures

The file exposes a line-oriented data contract rather than language-level APIs:

- Header metadata:
  - Unicode version: `17.0.0`
  - File date: `2025-07-24`
  - Normative references to UAX #11 and UAX #44
- Record format:
  - Field 0: a single code point or inclusive range such as `0020` or `3400..4DBF`
  - Field 1: width class `A`, `F`, `H`, `N`, `Na`, or `W`
  - Trailing `#` comments: general category, name/range name, and count
- Global defaults declared in comments:
  - `@missing: 0000..10FFFF; N`
  - Explicit default-wide exceptions for unassigned code points in CJK blocks and for undesignated code points in planes 2 and 3
- Terminator:
  - Final `# EOF` marker

For a consumer, the natural in-memory structure is an ordered list of `(start, end, width_class, comment_metadata)` entries plus a separate representation for the documented default rules.

## Control Flow

There is no executable control flow in the file itself, but the data is structured for a predictable parsing flow:

1. Read header comments to determine version, licensing, and semantic rules.
2. Capture the `@missing` rule and the additional default-wide exceptions described above it.
3. Iterate over each non-comment data line, splitting on `;`.
4. Parse the left field as either a scalar code point or an inclusive hexadecimal range.
5. Normalize the right field to one of the six width classes.
6. Optionally retain trailing comment text for diagnostics or generated documentation.
7. Resolve lookups by first matching explicit ranges, then applying the documented defaults for uncovered code points.

The file is sorted in ascending code point order, which supports single-pass parsing, binary-search lookup tables, or range-compaction in any generator that consumes it.

## Dependencies

Direct dependencies are documentary rather than code-linked:

- Unicode Character Database formatting conventions from UAX #44
- East Asian width semantics from UAX #11
- Consumer-side parsers that understand:
  - hexadecimal scalar/range syntax
  - semicolon-separated property records
  - `#` comment stripping
  - special handling for `@missing` and block-level default rules

The file does not import other project files and does not declare build-time includes, but any tool that uses it implicitly depends on Unicode’s property-file grammar remaining stable.

## Integration Points

Likely integration points inside this subset are scripts or generators under `sources/gcc/contrib/unicode` that ingest UCD text files to build derived compiler tables. The most important interface boundary is between this raw Unicode upstream artifact and any GCC-side normalization step that converts ranges into generated source, lookup tables, or test fixtures.

Key integration expectations:

- Consumers must treat the file as authoritative external data, not hand-maintained GCC business logic.
- Regeneration workflows should preserve the Unicode version/date so generated outputs can be traced back to the exact upstream release.
- Any Unicode width-related diagnostics, library helpers, or generated tables should align with the explicit ranges plus the documented default-wide regions for CJK and supplementary planes.

## Risks

- Default-rule misimplementation: a parser that only honors explicit lines and ignores `@missing` or the documented wide defaults for planes 2 and 3 will produce wrong classifications for unlisted or reserved code points.
- Version drift: the file header identifies Unicode `17.0.0`; generated tables can silently become stale if other Unicode property files in the tree come from different releases.
- Comment-driven semantics: some critical behavior is described in comments rather than as machine-readable records, so simplistic parsers may miss it.
- Large-range handling: very large supplementary-plane ranges appear near the end of the file; consumers using narrow integer types or naive expansion into per-code-point tables may overflow memory or regress performance.
- Ambiguous-width handling: class `A` is context-sensitive in many rendering environments; downstream consumers need a deliberate policy instead of assuming `A` behaves exactly like `N` or `W`.

## Test/Build Signals

The file itself has no executable tests or build directives, but several signals are available to validate consumer behavior:

- Structural signals:
  - 2721 total lines
  - Header declares Unicode version/date and normative status
  - Trailing `# EOF` indicates a complete upstream snapshot
- Consistency signals a parser can check:
  - all data records use one of the six legal width classes
  - ranges are monotonically ordered and non-overlapping
  - final coverage semantics equal full Unicode range once `@missing` and documented defaults are applied
- Build/regeneration signals:
  - any GCC-generated artifact derived from this file should change when the Unicode version or affected ranges change
  - regression tests should include representative code points from `Na`, `A`, `W`, and the default-wide unassigned CJK/supplementary ranges

Because this file is pure source data, the strongest verification signal is successful parsing plus stable derived outputs from the Unicode-generation pipeline that consumes it.
