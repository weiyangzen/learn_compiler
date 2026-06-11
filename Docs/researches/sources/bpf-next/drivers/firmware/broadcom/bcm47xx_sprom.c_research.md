# Research: sources/bpf-next/drivers/firmware/broadcom/bcm47xx_sprom.c

Source group: `group-001291-9bb225de3b41`
Grouped report: `Docs/researches/groups/group-001291-9bb225de3b41_research.md`

## `sources/bpf-next/drivers/firmware/broadcom/bcm47xx_sprom.c`
- Purpose: synthesizes `struct ssb_sprom`/board data from Broadcom NVRAM when hardware SPROM is absent or inaccessible.
- Important symbols: parser helpers `create_key()`, `get_nvram_var()`, `nvram_read_*()` generators, the large revision-mask mapper `bcm47xx_sprom_fill_auto()`, bus-specific fillers `bcm47xx_get_sprom_ssb()` and `bcm47xx_get_sprom_bcma()`, and early registrar `bcm47xx_sprom_register_fallbacks()`.
- Dependencies/integration: depends on exported NVRAM access, SSB and BCMA APIs, MAC helpers, and built-in bus support; registers fallback callbacks at `fs_initcall()` so bus drivers can request SPROM very early.
- Risks/study notes: the NVRAM-to-SPROM mapping table is large and manual, so revision-mask mistakes are easy to introduce; `mac_addr_used` is global mutable state for synthesized MACs; many parse failures degrade to warnings/partial data; BCMA prefix aliasing only searches `devpath0..2`.
