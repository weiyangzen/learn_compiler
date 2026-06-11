# Research: sources/bpf-next/drivers/media/platform/mediatek/vcodec/Kconfig

Source group: `group-002188-ae7ffc88d040`
Grouped report: `Docs/researches/groups/group-002188-ae7ffc88d040_research.md`

## `sources/bpf-next/drivers/media/platform/mediatek/vcodec/Kconfig`
- Purpose: build-time configuration for the MediaTek video codec driver family.
- Important symbols/config: `VIDEO_MEDIATEK_VCODEC` depends on V4L2 mem2mem, IOMMU, `VIDEO_DEV`, arch/test gates, and either VPU or SCP firmware path; it selects DMA-contig, mem2mem core, codec standards, and media controller support.
- Dependencies/integration: mirror-dependency lines force module/built-in parity with `VIDEO_MEDIATEK_VPU` and `MTK_SCP`; helper booleans `VIDEO_MEDIATEK_VCODEC_SCP/VPU` are auto-selected to compile the relevant backend shims.
- Risks/study notes: firmware transport choice is compile-time visible but runtime-selected by DT properties later; COMPILE_TEST branches allow partial builds without real MediaTek infrastructure.
