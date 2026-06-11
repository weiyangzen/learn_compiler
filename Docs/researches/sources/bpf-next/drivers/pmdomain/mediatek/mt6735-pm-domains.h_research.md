# Research: sources/bpf-next/drivers/pmdomain/mediatek/mt6735-pm-domains.h

Source group: `group-003096-a10fa23e869e`
Grouped report: `Docs/researches/groups/group-003096-a10fa23e869e_research.md`

## `sources/bpf-next/drivers/pmdomain/mediatek/mt6735-pm-domains.h`
Purpose: SoC description table for MT6735 domains used by the common `mtk-pm-domains` driver.

Important symbols/configuration: `scpsys_domain_data_mt6735[]`, `mt6735_scpsys_data`; per-domain `sta_mask`, `ctl_offs`, SRAM bits, and `bp_cfg` bus-protection entries.

Dependencies: shared schema in `mtk-pm-domains.h`, DT IDs from `mediatek,mt6735-power-controller.h`.

Integration role: pure data source for probe-time domain creation.

Risks/study notes: `VEN` uses raw `BIT(8)` instead of a named `PWR_STATUS_*` macro, so that entry is worth double-checking against hardware docs. Only some domains declare bus protection, implying others rely solely on SRAM/power control sequencing.
