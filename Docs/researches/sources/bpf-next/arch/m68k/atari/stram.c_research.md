# Research: sources/bpf-next/arch/m68k/atari/stram.c

Source group: `group-000753-96d83a49e49c`
Grouped report: `Docs/researches/groups/group-000753-96d83a49e49c_research.md`

## `sources/bpf-next/arch/m68k/atari/stram.c`
- Purpose: allocator for reserved Atari ST-RAM, guaranteeing allocations from DMA/legacy-compatible memory.
- Important symbols: `atari_stram_init()`, `atari_stram_reserve_pages()`, `atari_stram_map_pages()`, translation helpers `atari_stram_to_virt/phys`, and alloc/free APIs `atari_stram_alloc()` / `atari_stram_free()`.
- Dependencies: early memory inventory `m68k_memory[]`, memblock or `ioremap` depending on whether the kernel itself resides in ST-RAM, and kernel resource management.
- Integration role: reserves a configurable ST-RAM pool (`stram_pool`, default 1 MiB) during early boot and exposes later allocations to drivers.
- Risks/study notes: behavior differs sharply depending on `kernel_in_stram`. When the kernel is outside ST-RAM, the pool starts at physical page 1 to avoid supervisor-only low memory. Pool size is global and fixed via early param `stram_pool=`.
