# Research: sources/bpf-next/arch/sh/mm/uncached.c

Source group: `group-000884-e77c5d23eca4`
Grouped report: `Docs/researches/groups/group-000884-e77c5d23eca4_research.md`

## `sources/bpf-next/arch/sh/mm/uncached.c`
Purpose: tracks SH uncached virtual alias region. Important symbols: exported globals `uncached_start`, `uncached_end`, `cached_to_uncached`, `uncached_size`; helpers `virt_addr_uncached()`, `uncached_init()`, `uncached_resize()`. Dependencies: SH address-space constants like `P2SEG`, `memory_end`, build-time `CONFIG_29BIT`/`CONFIG_MMU`. Integration role: centralizes uncached window boundaries for code needing cache-bypassed mappings. Risks/study notes: default `cached_to_uncached = SZ_512M` is explicitly only valid in 29-bit mode until early PMB init adjusts it in 32-bit mode.
