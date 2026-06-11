# Research: sources/elfutils/libelf/elf_next.c

Source group: `group-004716-88a1ba6413a0`
Grouped report: `Docs/researches/groups/group-004716-88a1ba6413a0_research.md`

## `sources/elfutils/libelf/elf_next.c`
- Purpose: advances an archive parent to the next member after a child descriptor.
- Important symbols: `elf_next`; bumps `parent->state.ar.offset` by header + padded member size, then calls `__libelf_next_arhdr_wrlock`.
- Dependencies/integration: only meaningful for archive-member descriptors with a `parent`; returns `ELF_C_NULL` at end/error.
- Risks/study notes: state is stored on the parent archive descriptor, so iteration is inherently mutable and not independent across child handles.
