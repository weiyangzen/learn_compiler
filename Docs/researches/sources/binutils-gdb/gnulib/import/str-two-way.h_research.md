# Research: sources/binutils-gdb/gnulib/import/str-two-way.h

Source group: `group-000426-054907683834`
Grouped report: `Docs/researches/groups/group-000426-054907683834_research.md`

## `sources/binutils-gdb/gnulib/import/str-two-way.h`
Purpose: reusable implementation of linear-time substring search using the Two-Way algorithm, with a Boyer-Moore-style bad-character table for long needles. Important symbols are caller-supplied macros `RETURN_TYPE`, `AVAILABLE`, optional `CMP_FUNC` and `CANON_ELEMENT`, and the exported helpers `critical_factorization`, `two_way_short_needle`, `two_way_long_needle`, plus `LONG_NEEDLE_THRESHOLD`. Dependencies are only `<limits.h>` and `<stdint.h>` plus the caller’s macros; integration role is as a header-only algorithm body shared by functions like `strstr`/`memmem`/case-insensitive variants without duplicating logic. Risks: correctness depends on callers defining `AVAILABLE` and canonicalization consistently, stack cost for `shift_table[1U << CHAR_BIT]` becomes prohibitive when `CHAR_BIT` is large, and the algorithm assumes non-empty needles. Study notes: the file cleanly separates preprocessing (`critical_factorization`, shift table) from search, and the periodic-vs-nonperiodic split is the core optimization to understand.
