# Research: sources/binutils-gdb/libiberty/bsearch.c

Source group: `group-000521-5a453b336f7a`
Grouped report: `Docs/researches/groups/group-000521-5a453b336f7a_research.md`

## `sources/binutils-gdb/libiberty/bsearch.c`
- Purpose: compatibility `bsearch` implementation.
- Important symbols: `bsearch(key, base, nmemb, size, compar)`.
- Dependencies/configuration: includes `config.h`, `ansidecl.h`; uses caller comparator.
- Integration role: libc replacement when host lacks `bsearch`.
- Risks:
  - Local variable `lim` is `int` while input `nmemb` is `size_t`; large arrays can truncate on platforms where `size_t` exceeds `int`.
- Study notes: classic Berkeley implementation; right-half step decrements `lim` before the loop shift.
