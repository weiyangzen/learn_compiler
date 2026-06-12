# Research: sources/gcc/contrib/unicode/gen_libstdcxx_unicode_data.py

## Purpose
This is the main libstdc++ Unicode table generator for `bits/unicode-data.h`, supplying static data used by `std::format` width estimation and Unicode text segmentation helpers.

## Important APIs/data structures
The reusable helpers are `find_edges(vals, init=None)` and `process_code_points(code_points, val)`. The major generated structures are `__width_edges`, `__escape_edges`, `_Gcb_property` plus `__gcb_edges`, `_InCB` plus `__incb_linkers` and `__incb_edges`, and `__xpicto_edges`. The script also enforces a version contract through `_GLIBCXX_GET_UNICODE_DATA != 160000`.

## Control flow
The script prints header boilerplate first, then repeatedly reinitializes `all_code_points` for different property domains. For each domain it streams one Unicode data file, regex-matches the relevant records, expands code point ranges into a dense array, compresses changes with `find_edges`, and prints a C++ constexpr table. It handles width, escaping by general category, grapheme-cluster-break properties, Indic conjunct break properties, and `Extended_Pictographic` data in sequence.

## Dependencies
It depends on `sys`, `re`, `math`, and `os`, plus five external Unicode inputs in the working directory: `EastAsianWidth.txt`, `DerivedCoreProperties.txt`, `GraphemeBreakProperty.txt`, `emoji-data.txt`, and `DerivedGeneralCategory.txt`.

## Integration points
Its direct integration target is `../../libstdc++-v3/include/bits/unicode-data.h`. The generated tables back libstdc++ internals for formatting width calculations, escaping decisions, grapheme cluster state transitions, Indic conjunct processing, and extended pictographic checks.

## Risks
The implementation allocates dense arrays sized to all Unicode scalar values multiple times, which is simple but memory-intensive. It depends on regex-matched text layouts from Unicode source files and hard-codes libstdc++'s expected version macro value, so input/schema drift or header/version skew will break regeneration. It also bakes in extra width-2 ranges required by the C++ standard, so the output is not a pure Unicode-derived table.

## Test/build signals
The generated header starts with compile-time `#error` guards for misuse and version mismatch, making integration failures obvious during C++ compilation. Regeneration is deterministic, and each table block documents which Unicode source file it came from, which is useful when diffs need to be traced back to a specific upstream data update.
