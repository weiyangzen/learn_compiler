# Research: sources/bpf-next/sound/soc/mediatek/common/mtk-base-afe.h

Source group: `group-004363-199f35d3c822`
Grouped report: `Docs/researches/groups/group-004363-199f35d3c822_research.md`

## `sources/bpf-next/sound/soc/mediatek/common/mtk-base-afe.h`
Purpose: foundational data model for MediaTek AFE drivers.

Important symbols/configuration: `struct mtk_base_memif_data`, `struct mtk_base_irq_data`, `struct mtk_base_afe`, `struct mtk_base_afe_memif`, `struct mtk_base_afe_irq`, and `struct mtk_base_afe_dai`; also the SMC op enum for firmware-mediated resource control.

Dependencies/integration: consumed by nearly every MediaTek common source here. It describes how SoC-specific drivers provide register layouts, callback hooks, resource managers, memif arrays, and sub-DAI inventories.

Risks/study notes: this is effectively the ABI between common helpers and SoC-specific implementations. Fields with negative register indices are used as “not supported” sentinels, so callers must honor that convention consistently.
