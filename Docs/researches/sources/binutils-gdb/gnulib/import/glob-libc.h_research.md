# Research: sources/binutils-gdb/gnulib/import/glob-libc.h

Source group: `group-000420-d774b6ab1845`
Grouped report: `Docs/researches/groups/group-000420-d774b6ab1845_research.md`

## `sources/binutils-gdb/gnulib/import/glob-libc.h`
Purpose: libc-style `glob.h` definition block used by gnulib when synthesizing or replacing `glob` APIs. It defines flags, result structs, error codes, and prototypes, including 64-bit variants.

Important symbols: `glob_t`, `glob64_t`, `GLOB_*` flags, `glob`, `globfree`, `glob_pattern_p`. It also exposes alternate-directory callbacks when `GLOB_ALTDIRFUNC` is used.

Dependencies: `<stddef.h>`, `struct dirent`, optionally `struct stat`/`stat64`, libc redirect macros. Integration role is the ABI/public-API shape consumed by `glob.c` and `glob.in.h`.

Risks/study notes: structure layout and redirects differ under `__USE_LARGEFILE64` and `__USE_TIME_BITS64`, so ABI compatibility is configuration-sensitive.
