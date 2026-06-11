# Research: sources/binutils-gdb/bfd/elf-strtab.c

Source group: `group-000099-759c221aec65`
Grouped report: `Docs/researches/groups/group-000099-759c221aec65_research.md`

## `sources/binutils-gdb/bfd/elf-strtab.c`
- Purpose: ELF string table builder with reference counting, save/restore support for `--as-needed`, and suffix merging to reduce final string table size.
- Important symbols/config: `elf_strtab_hash_entry` tracks `len`, `refcount`, and either final `index` or suffix-parent pointer; `_bfd_elf_strtab_add`, `{add,del}ref`, `_bfd_elf_strtab_save/_restore`, `_bfd_elf_strtab_finalize`, and `_bfd_elf_strtab_emit` define the lifecycle.
- Dependencies/integration: uses BFD hash tables plus `qsort`; finalization mutates entries from logical indices to file offsets, and `_bfd_elf_strtab_offset` consumes refcounts while assigning output offsets.
- Risks: state transitions are destructive and phase-sensitive (`sec_size == 0` assertions before finalize, refcount decrement during offset lookup after finalize); suffix merging overloads `len` sign to encode state; removed/restored entries stay in the hash table with `len = 0`; the visible code includes a likely typo in `_bfd_elf_strtab_init` (`elf_strtab_hasn_entry`) that would be build-breaking if literal.
- Study notes: suffix merging sorts strings in reverse-character order so shorter strings can point inside longer ones; only referenced strings survive final output, and the empty string is special-cased at offset 0.
