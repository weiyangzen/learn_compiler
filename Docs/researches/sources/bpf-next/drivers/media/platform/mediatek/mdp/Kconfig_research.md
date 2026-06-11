# Research: sources/bpf-next/drivers/media/platform/mediatek/mdp/Kconfig

Source group: `group-002187-b9d8fb8595f4`
Grouped report: `Docs/researches/groups/group-002187-b9d8fb8595f4_research.md`

## `sources/bpf-next/drivers/media/platform/mediatek/mdp/Kconfig`
- Purpose: Kconfig entry for legacy MediaTek MDP mem2mem driver.
- Important configuration: `CONFIG_VIDEO_MEDIATEK_MDP` depends on V4L2 mem2mem/media/platform prerequisites and selects DMA-contig, mem2mem core, and MediaTek VPU support.
- Dependencies: `MTK_IOMMU`, `MTK_SMI`, `VIDEO_DEV`, `ARCH_MEDIATEK`, `VIDEO_MEDIATEK_VPU`.
- Integration role: build-time gate for `mtk-mdp` module.
- Risks: hard select of VPU support reflects firmware dependency; the help text is MT8173-specific.
- Study notes: this is the older VPU-backed MDP generation, distinct from `mdp3`.
