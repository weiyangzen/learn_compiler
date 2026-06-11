# Research: sources/bpf-next/drivers/pmdomain/mediatek/mtk-scpsys.c

Source group: `group-003096-a10fa23e869e`
Grouped report: `Docs/researches/groups/group-003096-a10fa23e869e_research.md`

## `sources/bpf-next/drivers/pmdomain/mediatek/mtk-scpsys.c`
Purpose: legacy MediaTek SCPSYS PM-domain implementation for older SoCs, separate from the newer data-driven `mtk-pm-domains.c`.

Important symbols/configuration: local `scp_domain_data`, `scp_domain`, `scp_soc_data`; direct power sequencing `scpsys_power_on/off`; platform-specific static domain arrays for MT2701, MT2712, MT6797, MT7622, MT7623A, MT8173; subdomain arrays for selected SoCs.

Dependencies: clocks, regulators, `infracfg` bus-protection helpers, generic PM domains, syscon, DT compatibles such as `"mediatek,mt2701-scpsys"` and `"mediatek,mt8173-scpsys"`.

Integration role: older built-in provider that registers onecell genpd data and hardcoded parent/subdomain topology from static C tables rather than child-node-described domains.

Risks/study notes: MT8173 appears in both this driver and the newer `mtk-pm-domains` stack, so compatible strings determine which model is used. This driver has a simpler single-mask bus-protection model and no HW-voter/RTFF/ext-buck support, which marks the architectural difference from the newer framework.
