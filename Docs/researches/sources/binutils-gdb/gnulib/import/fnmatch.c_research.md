# Research: sources/binutils-gdb/gnulib/import/fnmatch.c

Source group: `group-000420-d774b6ab1845`
Grouped report: `Docs/researches/groups/group-000420-d774b6ab1845_research.md`

## `sources/binutils-gdb/gnulib/import/fnmatch.c`
Purpose: main `fnmatch` implementation, supporting multibyte and wide-character matching, GNU extensions, and glibc-specific locale/collation behavior. It instantiates the pattern engine twice via `fnmatch_loop.c`.

Important symbols: `fnmatch`, `internal_fnmatch`, `internal_fnwmatch`, `posixly_correct`, `NO_LEADING_PERIOD`, `FNM_EXTMATCH`, `FNM_CASEFOLD`. Wide-character mode converts both pattern and string with `mbsrtowcs`, using stack buffers when small.

Dependencies: `fnmatch_loop.c`, `flexmember.h`, `idx.h` or glibc `ptrdiff_t`, locale internals when `_LIBC`, and wide-char APIs. Integration role is the public matcher used directly and by `glob`.

Risks/study notes: returns `-1` for multibyte conversion errors and `-2` for allocation/overflow failures in some paths, not just `FNM_NOMATCH`. Behavior varies materially between glibc-internal builds and generic builds because collation equivalence/class support is only “correct” under glibc locale internals.
