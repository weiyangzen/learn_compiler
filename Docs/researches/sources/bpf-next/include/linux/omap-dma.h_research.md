# Research: sources/bpf-next/include/linux/omap-dma.h

Source group: `group-003794-6514b2114d5b`
Grouped report: `Docs/researches/groups/group-003794-6514b2114d5b_research.md`

## `sources/bpf-next/include/linux/omap-dma.h`
- Large legacy OMAP DMA API/header. It defines register/bit constants, channel/device descriptors, platform data, and the old procedural DMA control surface.
- Important symbols/config: many register/IRQ/errata macros; `struct omap_dma_channel_params`, `struct omap_dma_lch`, `struct omap_system_dma_plat_info`; APIs like `omap_request_dma()`, `omap_free_dma()`, and, under USB/FB configs, transfer programming/start/stop helpers. Comments explicitly say new code should prefer generic `dmaengine`.
- Dependencies/integration: highly platform-specific, mixing core DMA bookkeeping, SoC capability flags, and per-board slave mapping. Uses `CONFIG_ARCH_OMAP1`, `CONFIG_ARCH_OMAP2PLUS`, `CONFIG_USB_OMAP`, and `CONFIG_FB_OMAP`.
- Risks/study notes: this is effectively hardware ABI plus legacy kernel ABI. Many macros encode silicon errata/workarounds and mode bits, so mistakes here are low-level and architecture-coupled. Study the struct layout and conditional APIs before touching any caller.
