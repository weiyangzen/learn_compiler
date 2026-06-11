# Research: sources/bpf-next/drivers/pmdomain/mediatek/mt6795-pm-domains.h

Source group: `group-003096-a10fa23e869e`
Grouped report: `Docs/researches/groups/group-003096-a10fa23e869e_research.md`

## `sources/bpf-next/drivers/pmdomain/mediatek/mt6795-pm-domains.h`
Purpose: MT6795 SCPSYS domain metadata.

Important symbols/configuration: `scpsys_bus_prot_blocks_mt6795[]` declares `BUS_PROT_BLOCK_INFRA`; domain table includes `vdec`, `venc`, `isp`, `mm`, `mjc`, `audio`, `mfg_async`, `mfg_2d`, `mfg`.

Dependencies: shared bus-protection macros and DT IDs from `mt6795-power.h`.

Integration role: feeds the generic Mediatek direct-control driver with offsets, masks, and bus-protection sequences.

Risks/study notes: `MJC` uses literal offset `0x298` and `BIT(20)` status rather than shared macros, which looks like a one-off hardware block. The `mfg` path has the richest protection mask set and is likely a key bring-up dependency chain.
