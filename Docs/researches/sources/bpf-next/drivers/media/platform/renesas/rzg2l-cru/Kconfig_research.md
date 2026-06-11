# Research: sources/bpf-next/drivers/media/platform/renesas/rzg2l-cru/Kconfig

Source group: `group-002203-94bf06f6a6f9`
Grouped report: `Docs/researches/groups/group-002203-94bf06f6a6f9_research.md`

## `sources/bpf-next/drivers/media/platform/renesas/rzg2l-cru/Kconfig`
- Purpose: build-time configuration for the RZ/G2L-family CSI-2 receiver and CRU capture drivers.
- Important symbols: `VIDEO_RZG2L_CSI2` and `VIDEO_RZG2L_CRU`.
- Dependencies/config: both require `V4L_PLATFORM_DRIVERS`, `VIDEO_DEV`, `OF`, and Renesas arch or `COMPILE_TEST`; CSI-2 selects `RESET_CONTROLLER`, `MEDIA_CONTROLLER`, `V4L2_FWNODE`, subdev API; CRU selects `VIDEOBUF2_DMA_CONTIG` and media-controller pieces.
- Integration role: CSI-2 is a subdevice bridge, CRU is the capture endpoint; Kconfig keeps them separable but aligned around MC/subdev infrastructure.
- Risks/study notes: nothing runtime here, but the split implies the CRU can probe without bundling the CSI-2 object file, relying on async graph binding at runtime.
