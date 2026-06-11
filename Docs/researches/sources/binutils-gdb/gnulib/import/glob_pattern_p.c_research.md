# Research: sources/binutils-gdb/gnulib/import/glob_pattern_p.c

Source group: `group-000420-d774b6ab1845`
Grouped report: `Docs/researches/groups/group-000420-d774b6ab1845_research.md`

## `sources/binutils-gdb/gnulib/import/glob_pattern_p.c`
Purpose: implement `glob_pattern_p` as a thin wrapper over `__glob_pattern_type`. It reports whether a pattern definitely contains glob metacharacters.

Important symbols: `__glob_pattern_p`, `glob_pattern_p`, `weak_alias`. It returns true only when classification is exactly `GLOBPAT_SPECIAL`.

Dependencies: `glob.h`, `glob_internal.h`, optional `libc-config.h`. Integration role is a public utility and an internal optimization hint for globbing callers.

Risks/study notes: unmatched bracket patterns do not count as “pattern contains metacharacters” here, because only `GLOBPAT_SPECIAL` returns true.
