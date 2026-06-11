# Research: sources/bpf-next/drivers/pmdomain/mediatek/mt8173-pm-domains.h

Source group: `group-003096-a10fa23e869e`
Grouped report: `Docs/researches/groups/group-003096-a10fa23e869e_research.md`

## `sources/bpf-next/drivers/pmdomain/mediatek/mt8173-pm-domains.h`
Purpose: MT8173 metadata for the newer `mtk-pm-domains` driver.

Important symbols/configuration: domains for multimedia, GPU tiers, USB, audio; `scpsys_bus_prot_blocks_mt8173[] = { BUS_PROT_BLOCK_INFRA }`; `mfg_async` carries `MTK_SCPD_DOMAIN_SUPPLY`.

Dependencies: `mt8173-power.h`, shared Mediatek PM-domain header.

Integration role: one of the SoC tables selected by OF compatible in `mtk-pm-domains.c`.

Risks/study notes: this overlaps in SoC coverage with legacy `mtk-scpsys.c`, which also supports MT8173 but via a different data model. That dual support is an important study point for migration history and DTS compatibility.
