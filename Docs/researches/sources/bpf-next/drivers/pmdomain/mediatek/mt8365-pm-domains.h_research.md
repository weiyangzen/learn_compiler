# Research: sources/bpf-next/drivers/pmdomain/mediatek/mt8365-pm-domains.h

Source group: `group-003096-a10fa23e869e`
Grouped report: `Docs/researches/groups/group-003096-a10fa23e869e_research.md`

## `sources/bpf-next/drivers/pmdomain/mediatek/mt8365-pm-domains.h`
Purpose: MT8365 domain data with custom helper macros for INFRA, INFRA_NAO, and SMI protection sequencing.

Important symbols/configuration: `MT8365_BUS_PROT_*` macros, `scpsys_bus_prot_blocks_mt8365[]`, and domain entries for `mm`, `venc`, `audio`, `conn`, `mfg`, `cam`, `vdec`, `apu`, `dsp`. `mm` sets `STRICT_BUS_PROTECTION` and `HAS_INFRA_NAO`.

Dependencies: `mediatek,mt8365-power.h`, shared PM-domain header plus NAO/SMI infrastructure.

Integration role: demonstrates the most specialized bus-protection description style in this subset, including inverted/reg-update protection entries.

Risks/study notes: `mm` is the clearest example of why `mtk-pm-domains.c` separates strict bus protection and INFRA_NAO handling. The macro layer hides substantial complexity, so tracing expansions is useful when studying sequencing bugs.
