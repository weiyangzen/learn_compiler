# Research: sources/bpf-next/drivers/pmdomain/mediatek/mt8189-pm-domains.h

Source group: `group-003096-a10fa23e869e`
Grouped report: `Docs/researches/groups/group-003096-a10fa23e869e_research.md`

## `sources/bpf-next/drivers/pmdomain/mediatek/mt8189-pm-domains.h`
Purpose: MT8189 domain metadata with split status-register banks and extensive protection register definitions.

Important symbols/configuration: custom `MT8189_SPM_PWR_STATUS*` and protection register offsets; `scpsys_bus_prot_blocks_mt8189[] = { INFRA, SMI }`; domains cover audio/ADSP, ISP, camera, display/media, USB, GPU, PCIe. Uses `BUS_PROT_WR_IGN_SUBCLK` for `MM_INFRA`.

Dependencies: `mediatek,mt8189-power.h`, shared domain framework.

Integration role: configures the generic driver for more complex register layouts, including MSB and XPU power-status spaces.

Risks/study notes: `MM_INFRA` explicitly splits bus protection into pre/post-subsys-clock phases, and `mtk-pm-domains.c` has dedicated logic for that case; this header is the reason that special-case exists. Several domains are `KEEP_DEFAULT_OFF`, so default boot-state mismatches will emit warnings.
