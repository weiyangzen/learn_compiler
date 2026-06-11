# Research: sources/bpf-next/drivers/pmdomain/mediatek/Kconfig

Source group: `group-003096-a10fa23e869e`
Grouped report: `Docs/researches/groups/group-003096-a10fa23e869e_research.md`

## `sources/bpf-next/drivers/pmdomain/mediatek/Kconfig`
Purpose: build-time menu for MediaTek/Airoha PM-domain drivers.

Important symbols/configuration: `MTK_SCPSYS`, `MTK_SCPSYS_PM_DOMAINS`, `MTK_MFG_PM_DOMAIN`, `AIROHA_CPU_PM_DOMAIN`. `MTK_MFG_PM_DOMAIN` is explicitly required for Mali GPU support on MT8196/MT6991. `AIROHA_CPU_PM_DOMAIN` depends on SMCCC.

Dependencies: OF, PM, REGMAP, `PM_GENERIC_DOMAINS`, `MAILBOX`, `COMMON_CLK`, `HAVE_ARM_SMCCC`, `MTK_INFRACFG`; `MTK_MFG_PM_DOMAIN` implies `MTK_GPUEB_MBOX`.

Integration role: selects which implementation objects in the sibling `Makefile` are built.

Risks/study notes: there are two parallel MediaTek generic-domain implementations in this subset (`mtk-scpsys` and `mtk-pm-domains`); config split indicates old and new controller families coexist rather than one replacing the other.
