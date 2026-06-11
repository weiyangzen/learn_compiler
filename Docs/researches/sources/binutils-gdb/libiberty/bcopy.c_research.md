# Research: sources/binutils-gdb/libiberty/bcopy.c

Source group: `group-000521-5a453b336f7a`
Grouped report: `Docs/researches/groups/group-000521-5a453b336f7a_research.md`

## `sources/binutils-gdb/libiberty/bcopy.c`
- Purpose: compatibility implementation of overlap-safe `bcopy`.
- Important symbols: `bcopy(const void *src, void *dest, size_t len)`.
- Dependencies/configuration: none beyond `<stddef.h>`.
- Integration role: fallback for deprecated BSD byte-copy API.
- Risks:
  - Manual overlap handling is correct in intent, but arithmetic uses `(len - 1)` before the loop; `len == 0` makes those pointers formally point before the object even though loop body will not execute.
- Study notes: this is basically a hand-written `memmove`.
