# Research: sources/elfutils/libelf/elf32_newehdr.c

Source group: `group-004715-a1382ce568be`
Grouped report: `Docs/researches/groups/group-004715-a1382ce568be_research.md`

## `sources/elfutils/libelf/elf32_newehdr.c`
Purpose: creates or returns a writable in-memory ELF header for an ELF handle.

Important symbols/configuration:
- `elfw2(...,newehdr)` validates handle kind, sets class if unset, rejects class mismatches, and initializes `ehdr` from embedded storage `ehdr_mem`.
- Zeroes the header with `memset`.
- Marks `ehdr_flags |= ELF_F_DIRTY`.

Dependencies:
- `libelfP.h`, libc `stdlib.h`/`string.h`.
- Uses libelf lock and error infrastructure.

Integration role:
- Constructor path for building or editing ELF objects in memory.
- Uses in-descriptor storage rather than heap allocation for the header itself.

Risks:
- Silent reuse if a header already exists; callers expecting a fresh header get the existing one unchanged except for the initial creation case.
- Class becomes fixed on first creation and later mismatched accessors will fail.

Study notes:
- Unlike section/program-header creation, this header does not allocate dynamically.
- Dirty-flag propagation is local to the header here; broader file rewrite signaling is handled elsewhere.
