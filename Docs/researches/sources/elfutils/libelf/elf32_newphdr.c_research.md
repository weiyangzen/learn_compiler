# Research: sources/elfutils/libelf/elf32_newphdr.c

Source group: `group-004715-a1382ce568be`
Grouped report: `Docs/researches/groups/group-004715-a1382ce568be_research.md`

## `sources/elfutils/libelf/elf32_newphdr.c`
Purpose: creates, resizes, clears, or removes the program header table for an ELF handle.

Important symbols/configuration:
- `elfw2(...,newphdr)(Elf *elf, size_t count)`.
- Validates handle kind, class, presence of an ELF header, and that `count` fits the 32-bit `Word` used for `e_phnum`/extended storage.
- `count == 0` removes the table, resets `e_phnum`, clears section-0 `sh_info` if present, and sets `e_phentsize`.
- Nonzero counts reallocate `phdr`, zero-fill it, set `e_phnum`, and when `count >= PN_XNUM` store the true count in section 0 `sh_info`.
- Marks `phdr_flags` dirty/malloced and marks the whole ELF handle dirty when layout changes.

Dependencies:
- `libelfP.h`, libc allocation/string/assert headers.
- Uses `elf_typesize`, `PN_XNUM`, section-list internals, and libelf error/lock helpers.

Integration role:
- Primary mutation API for program-header-table construction.
- Handles ELF extended program-header count encoding through section 0.

Risks:
- Requires section 0 header availability for extended counts; missing/corrupt section 0 blocks large tables.
- `realloc` preserves old contents on failure, but the code immediately zeroes the new buffer on success, so this is a destructive “replace contents” API.
- Dirty flags imply downstream rewrite requirements; callers must not assume incremental persistence.

Study notes:
- The comment about `count` fitting a 32-bit word is important: even on 64-bit hosts, ELF encoding limits matter.
- Extended-count support is tied directly to `PN_XNUM` semantics from `elf.h`.
