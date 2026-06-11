# Research: sources/bpf-next/drivers/media/platform/mediatek/vpu/Kconfig

Source group: `group-002190-b1e9a0ec6931`
Grouped report: `Docs/researches/groups/group-002190-b1e9a0ec6931_research.md`

## `sources/bpf-next/drivers/media/platform/mediatek/vpu/Kconfig`
- Purpose: Kconfig entry for the standalone MediaTek VPU support driver.
- Important symbols/configuration: `CONFIG_VIDEO_MEDIATEK_VPU` is tristate, depends on mem2mem/video device support and MediaTek arch or `COMPILE_TEST`.
- Dependencies: kernel Kconfig symbols.
- Integration role: enables the firmware-loading/IPI transport used by older VPU-backed codec stacks.
- Risks: none in code, but selecting this option is necessary for MT8173-style VPU transport support.
- Study notes: help text frames this as the firmware/communication layer for both decode and encode.
