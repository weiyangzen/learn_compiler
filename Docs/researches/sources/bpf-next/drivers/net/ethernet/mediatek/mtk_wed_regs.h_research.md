# Research: sources/bpf-next/drivers/net/ethernet/mediatek/mtk_wed_regs.h

Source group: `group-002548-3cf0ec5924ab`
Grouped report: `Docs/researches/groups/group-002548-3cf0ec5924ab_research.md`

## `sources/bpf-next/drivers/net/ethernet/mediatek/mtk_wed_regs.h`
- Purpose: central register map and descriptor-layout header for MediaTek WED/WDMA/WPDMA/WO/RRO blocks.
- Important symbols/configuration: defines packed DMA descriptor `struct mtk_wdma_desc`; exposes hundreds of register offsets and bitfields such as `MTK_WED_RESET`, `MTK_WED_CTRL`, queue/ring register families, interrupt masks, and RRO/AMSDU control fields.
- Dependencies/integration: consumed by both WO firmware/bootstrap logic and the wider WED datapath; these macros are effectively the hardware ABI for MMIO programming.
- Risks/study notes: duplicate macro names exist in the file (`MTK_WED_PCIE_CFG_BASE`, some RX BM fields), which is legal at preprocess time if identical but makes audits harder; packed/aligned descriptor definitions are ABI-sensitive and should be checked carefully against device manuals.
