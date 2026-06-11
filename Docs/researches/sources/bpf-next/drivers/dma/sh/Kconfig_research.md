# Research: sources/bpf-next/drivers/dma/sh/Kconfig

Source group: `group-001269-05daa71c52b1`
Grouped report: `Docs/researches/groups/group-001269-05daa71c52b1_research.md`

## `sources/bpf-next/drivers/dma/sh/Kconfig`
- Purpose: configuration menu for Renesas/SuperH DMA support and related controllers.
- Important symbols/configuration: base helper option `SH_DMAE_BASE`; controller options `SH_DMAE`, `RCAR_DMAC`, `RENESAS_USB_DMAC`, `RZ_DMAC`; `RENESAS_DMA` internal bool selected by others.
- Dependencies: architecture guards (`SUPERH`, `ARCH_RENESAS`, `COMPILE_TEST`) and DMA engine core.
- Integration role: controls which SH/Renesas DMA helper/core drivers build within `drivers/dma/sh/`.
- Risks: none visible in the config text.
- Study notes: `SH_DMAE_BASE` is the shared helper layer; individual controllers opt into it or directly select `RENESAS_DMA`.
