# Research: sources/binutils-gdb/gnulib/import/glob_internal.h

Source group: `group-000420-d774b6ab1845`
Grouped report: `Docs/researches/groups/group-000420-d774b6ab1845_research.md`

## `sources/binutils-gdb/gnulib/import/glob_internal.h`
Purpose: shared internal pattern classifier for `glob` and `glob_pattern_p`. It distinguishes plain strings, definite specials, backslash quoting, and unmatched bracket presence.

Important symbols: `GLOBPAT_NONE`, `GLOBPAT_SPECIAL`, `GLOBPAT_BACKSLASH`, `GLOBPAT_BRACKET`, `__glob_pattern_type`. It returns `SPECIAL` early on `?`, `*`, or a complete `[]` pair.

Dependencies: none beyond standard C. Integration role is a small but central helper for deciding whether full directory scanning is necessary.

Risks/study notes: an unmatched `[` is tracked separately as `GLOBPAT_BRACKET`, not immediately “special”; callers decide how to treat it. Backslash handling depends on the `quote` parameter, not compile-time platform rules.
