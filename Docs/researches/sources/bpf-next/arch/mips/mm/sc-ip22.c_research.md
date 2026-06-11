# Research: sources/bpf-next/arch/mips/mm/sc-ip22.c

Source group: `group-000794-8bf78340021e`
Grouped report: `Docs/researches/groups/group-000794-8bf78340021e_research.md`

## `sources/bpf-next/arch/mips/mm/sc-ip22.c`
- Purpose: SGI Indy/IP22 secondary-cache management backend.
- Important symbols/config: `indy_sc_wipe()` is hand-written MIPS3 assembly that enters 64-bit mode temporarily and writes through a cache alias window; `indy_sc_wback_invalidate()` handles wraparound in the physically indexed cache; `indy_sc_enable()`/`indy_sc_disable()` toggle the cache via CP0 and magic addresses; `indy_sc_probe()` reads EEPROM byte 17 for size.
- Dependencies/integration: registers a `struct bcache_ops indy_sc_ops` into global `bcops` from `indy_sc_init()`.
- Risks/study notes: highly hardware-specific magic constants and CP0 sequencing. Zero-length DMA flushes BUG, and the aliasing/wrap logic is a likely regression hotspot.
