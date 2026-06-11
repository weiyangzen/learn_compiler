# Research: sources/bpf-next/include/asm-generic/agp.h

Source group: `group-003711-a84ba9915183`
Grouped report: `Docs/researches/groups/group-003711-a84ba9915183_research.md`

## `sources/bpf-next/include/asm-generic/agp.h`
- Purpose: generic AGP fallback hooks.
- Important symbols: no-op `map_page_into_agp`/`unmap_page_from_agp` and `flush_agp_cache()` as `mb()`.
- Dependencies/integration: depends on `asm/io.h` for barriers; used where architectures lack special AGP handling.
- Risks/study notes: this is a stub compatibility layer. The only real semantic guarantee is a memory barrier on cache flush.
