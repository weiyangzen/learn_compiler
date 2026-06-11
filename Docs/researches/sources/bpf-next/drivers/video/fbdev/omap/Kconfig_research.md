# Research: sources/bpf-next/drivers/video/fbdev/omap/Kconfig

Source group: `group-003489-6908c2cf5a43`
Grouped report: `Docs/researches/groups/group-003489-6908c2cf5a43_research.md`

## `sources/bpf-next/drivers/video/fbdev/omap/Kconfig`
- Purpose: Kconfig surface for the legacy OMAP1 framebuffer stack and optional LCD-controller features.
- Important symbols/config: `FB_OMAP` main tristate; `FB_OMAP_LCDC_EXTERNAL`; `FB_OMAP_LCDC_HWA742`; `FB_OMAP_MANUAL_UPDATE`; `FB_OMAP_LCD_MIPID`; `FB_OMAP_DMA_TUNE`.
- Dependencies: `FB_OMAP` depends on `FB` and `ARCH_OMAP1 || (ARM && COMPILE_TEST)` and selects `FB_IOMEM_HELPERS`; some options additionally depend on `SPI_MASTER` or the external LCD-controller option.
- Integration role: compile-time feature gates for the OMAP fb implementation and associated external-panel/controller helpers referenced by the local Makefile.
- Risks: `FB_OMAP_LCDC_EXTERNAL` and manual-update options imply materially different runtime behavior for display refresh, but the implementation files are not shown here; `CONFIG_FB_OMAP` being built-in matters because `lcd_dma.o` is forced `obj-y`.
- Study notes: read together with the Makefile to understand which source files become part of the driver under each configuration combination.
