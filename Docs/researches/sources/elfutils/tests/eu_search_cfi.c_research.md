# Research: sources/elfutils/tests/eu_search_cfi.c

Source group: `group-004722-96bb4756f4de`
Grouped report: `Docs/researches/groups/group-004722-96bb4756f4de_research.md`

## `sources/elfutils/tests/eu_search_cfi.c`
Purpose: multithreaded stress test for `dwarf_next_cfi` over `.eh_frame`, `.debug_frame`, and `.zdebug_frame`. Important symbols: `handle_section`, `thread_work`, shared `ThreadData`, section decompression via `elf_compress{,_gnu}(...,0,0)`, and FDE->CIE verification. Dependencies/integration: `libelf`, `libdw`, `pthread`. Risk: all threads receive the same mutable `thread_data` object and may concurrently touch the same section/decompression state, so this is explicitly stressing thread-safety assumptions. Study note: useful if you are auditing concurrent read behavior in elfutils.
