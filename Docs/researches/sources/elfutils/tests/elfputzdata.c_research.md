# Research: sources/elfutils/tests/elfputzdata.c

Source group: `group-004722-96bb4756f4de`
Grouped report: `Docs/researches/groups/group-004722-96bb4756f4de_research.md`

## `sources/elfutils/tests/elfputzdata.c`
Purpose: tests compression and decompression round-trips for eligible sections using both standard ELF and GNU formats. Important symbols/config: mode `elf|gnu`, forced compression fallback with `ELF_CHF_FORCE`, size/contents checks before and after recompression, and special recompression of the section-header string table. Dependencies/integration: `libelf` compression support and non-allocated, non-`SHT_NOBITS` sections. Risk: some expectations are deliberately size-sensitive and could surface compressor behavior changes. Study note: this is a strong round-trip integrity test.
