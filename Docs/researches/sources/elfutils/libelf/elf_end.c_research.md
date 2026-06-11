# Research: sources/elfutils/libelf/elf_end.c

Source group: `group-004716-88a1ba6413a0`
Grouped report: `Docs/researches/groups/group-004716-88a1ba6413a0_research.md`

## `sources/elfutils/libelf/elf_end.c`
- Purpose: final destructor/reference-release path for `Elf` descriptors, including archive-child relationships, section data, mapped memory, and cached raw chunks.
- Important symbols: `elf_end`, `free_chunk`; handles refcounts, archive child unlinking, `eu_search_tree_fini`, section-list traversal, `ELF_F_MALLOCED` ownership, `munmap`, and recursive parent cleanup.
- Dependencies/integration: relies on consistent ownership flags across nearly every other file; archive descriptors retain long-name tables until children are gone.
- Risks/study notes: lock choreography is delicate because child teardown may need parent mutation; freeing rules differ for mmap-backed buffers, decompressed buffers, copied headers, and user-owned `Elf_Data` payloads.
