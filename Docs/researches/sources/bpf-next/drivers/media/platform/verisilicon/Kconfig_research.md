# Research: sources/bpf-next/drivers/media/platform/verisilicon/Kconfig

Source group: `group-002223-6165a0a38da3`
Grouped report: `Docs/researches/groups/group-002223-6165a0a38da3_research.md`

## `sources/bpf-next/drivers/media/platform/verisilicon/Kconfig`
- Purpose: Kconfig menu for Verisilicon platform media drivers in this subset, currently only the Hantro VPU family plus per-SoC feature toggles.
- Important symbols/configuration: root tristate `VIDEO_HANTRO`; feature toggle `VIDEO_HANTRO_HEVC_RFC`; per-platform booleans `VIDEO_HANTRO_IMX8M`, `VIDEO_HANTRO_SAMA5D4`, `VIDEO_HANTRO_ROCKCHIP`, `VIDEO_HANTRO_SUNXI`, `VIDEO_HANTRO_STM32MP25`.
- Dependencies/integration: selects V4L2 mem2mem/media-controller/vb2 helpers and gates platform object inclusion in the Makefile; most SoC options default `y` once `VIDEO_HANTRO` is enabled.
- Risks/study notes: HEVC RFC is explicitly opt-in because of bandwidth/memory tradeoffs; platform gating mixes architecture deps with `COMPILE_TEST`, so build coverage is broader than runtime support.
