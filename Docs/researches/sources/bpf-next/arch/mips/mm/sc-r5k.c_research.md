# Research: sources/bpf-next/arch/mips/mm/sc-r5k.c

Source group: `group-000794-8bf78340021e`
Grouped report: `Docs/researches/groups/group-000794-8bf78340021e_research.md`

## `sources/bpf-next/arch/mips/mm/sc-r5k.c`
- Purpose: R5000 secondary-cache management.
- Important symbols/config: fixed 32-byte lines, page-granular invalidate (`SC_PAGE`); `r5k_dma_cache_inv_sc()` invalidates page-at-a-time or blasts whole cache; `r5k_sc_enable/disable()` flip `R5K_CONF_SE`; `r5k_sc_probe()` derives cache size from `R5K_CONF_SS` when `CONF_SC` indicates presence.
- Dependencies/integration: exposes `r5k_sc_ops` via global `bcops`.
- Risks/study notes: invalidate granularity is coarse by design because the cache is physically indexed write-through. The logic assumes config bits are trustworthy.
