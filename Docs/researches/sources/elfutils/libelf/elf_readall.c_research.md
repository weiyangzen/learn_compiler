# Research: sources/elfutils/libelf/elf_readall.c

Source group: `group-004716-88a1ba6413a0`
Grouped report: `Docs/researches/groups/group-004716-88a1ba6413a0_research.md`

## `sources/elfutils/libelf/elf_readall.c`
- Purpose: eagerly reads the full file into memory when no mmap is present and propagates the new backing store to archive descendants.
- Important symbols: `__libelf_readall`, helper `set_address`; on success it marks `ELF_F_MALLOCED`, updates children’s `map_address`/offsets, and normalizes the top-level `start_offset` to zero.
- Dependencies/integration: used by `elf_cntl`, `elf_rawfile`, and any code needing full resident storage after fd detachment; child locking is coordinated through `libelf_acquire_all_children`/`release_all_children`.
- Risks/study notes: archive descendants have their offsets rewritten relative to the newly allocated buffer, so address/offset semantics change after this call.
