# Research: sources/binutils-gdb/gnulib/import/fnmatch_loop.c

Source group: `group-000420-d774b6ab1845`
Grouped report: `Docs/researches/groups/group-000420-d774b6ab1845_research.md`

## `sources/binutils-gdb/gnulib/import/fnmatch_loop.c`
Purpose: templated core pattern-matching engine shared by narrow and wide builds. It implements `?`, `*`, `[]`, escaped literals, slash/period rules, and ksh-style extmatch groups.

Important symbols: `FCT`, `EXT`, `END`, `STRUCT`, `NO_LEADING_PERIOD`, `CHAR_CLASS_MAX_LENGTH`. `EXT` parses alternation lists into flexible-array-backed pattern nodes; bracket handling includes POSIX character classes and glibc collation/equivalence constructs.

Dependencies: macro environment supplied by `fnmatch.c`, `flexmember.h`, and glibc locale internals in `_LIBC` builds. Integration role is the actual matcher logic behind `fnmatch`.

Risks/study notes: complex recursive/backtracking behavior can be expensive on adversarial patterns. There are many platform-conditional branches for collation data; understanding the generic build requires ignoring the glibc-only code paths.
