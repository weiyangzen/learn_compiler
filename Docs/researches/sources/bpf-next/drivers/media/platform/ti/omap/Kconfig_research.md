# Research: sources/bpf-next/drivers/media/platform/ti/omap/Kconfig

Source group: `group-002219-8dc8ac96fcd6`
Grouped report: `Docs/researches/groups/group-002219-8dc8ac96fcd6_research.md`

## `sources/bpf-next/drivers/media/platform/ti/omap/Kconfig`
- Purpose: Kconfig for the OMAP2/3 V4L2 display driver and its VRFB helper selection.
- Important symbols/configuration: hidden bool `VIDEO_OMAP2_VOUT_VRFB` defaults to `y` when `VIDEO_OMAP2_VOUT` and VRFB support are available; visible tristate `VIDEO_OMAP2_VOUT` depends on V4L platform drivers, MMU, OMAP framebuffer constraints, architecture, and `VIDEO_DEV`, and selects `VIDEOBUF2_DMA_CONTIG`.
- Dependencies: MMU, FB_OMAP2, OMAP2/3 or `COMPILE_TEST`, and optionally `OMAP2_VRFB`.
- Integration role: governs whether the `omap-vout` objects in the neighboring Makefile are built.
- Risks: the framebuffer dependency is strict for non-`COMPILE_TEST` builds, so this driver is tightly coupled to older OMAP display infrastructure.
- Study notes: only build metadata is visible here; no OMAP source files were included in this work item.
