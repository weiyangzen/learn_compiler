# Research: sources/bpf-next/arch/m68k/amiga/chipram.c

Source group: `group-000753-96d83a49e49c`
Grouped report: `Docs/researches/groups/group-000753-96d83a49e49c_research.md`

## `sources/bpf-next/arch/m68k/amiga/chipram.c`
- Purpose: Chip RAM resource allocator for memory that must live in Amiga chip-accessible RAM.
- Important symbols: exported `amiga_chip_size`, `amiga_chip_alloc()`, `amiga_chip_alloc_res()`, `amiga_chip_free()`, and `amiga_chip_avail()`.
- Dependencies: hardware-presence check `AMIGAHW_PRESENT(CHIP_RAM)`, kernel resource management (`request_resource`, `allocate_resource`), and Zorro-II address translation macros.
- Integration role: initialized by `config_amiga()`; used by early drivers like `amisound.c` that need DMA-visible chip memory.
- Risks/study notes: `amiga_chip_alloc_res()` is explicitly documented as not safe for freeing when used before `kmalloc()` is functional, but `amiga_chip_free()` still exists for normal later users. Allocation granularity is page-sized, which can waste space for tiny buffers.
