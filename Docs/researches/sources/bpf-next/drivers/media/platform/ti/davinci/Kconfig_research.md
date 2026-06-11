# Research: sources/bpf-next/drivers/media/platform/ti/davinci/Kconfig

Source group: `group-002219-8dc8ac96fcd6`
Grouped report: `Docs/researches/groups/group-002219-8dc8ac96fcd6_research.md`

## `sources/bpf-next/drivers/media/platform/ti/davinci/Kconfig`
- Purpose: build-time configuration for DaVinci VPIF capture and display platform drivers.
- Important symbols/configuration: `VIDEO_DAVINCI_VPIF_DISPLAY` and `VIDEO_DAVINCI_VPIF_CAPTURE`; both depend on platform V4L, `VIDEO_DEV`, DaVinci or `COMPILE_TEST`, and `I2C`. Capture also selects `V4L2_FWNODE`; both select `VIDEOBUF2_DMA_CONTIG`.
- Dependencies: kernel Kconfig symbols for architecture, media core, I2C, and vb2.
- Integration role: controls whether `vpif.c`, `vpif_capture.c`, and `vpif_display.c` are compiled and linked.
- Risks: capture/display are separate tristates but both pull in shared `vpif.o`; enabling one without matching platform wiring may still build but not probe usefully.
- Study notes: the Kconfig split mirrors the runtime split into a shared core (`vpif.c`) plus role-specific frontends.
