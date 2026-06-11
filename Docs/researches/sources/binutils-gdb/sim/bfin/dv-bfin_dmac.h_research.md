# Research: sources/binutils-gdb/sim/bfin/dv-bfin_dmac.h

Source group: `group-000596-5a15d2cdf833`
Grouped report: `Docs/researches/groups/group-000596-5a15d2cdf833_research.md`

## `sources/binutils-gdb/sim/bfin/dv-bfin_dmac.h`
Small interface header for DMAC users. It exposes `BFIN_DMAC_MDMA_BASE` plus `bfin_dmac_get_peer()` and `bfin_dmac_default_pmap()`, so other DMA-side code can derive peer devices and default peripheral maps. Study note: the real mapping policy lives in the `.c` tables; this header is only the public entrypoint.
