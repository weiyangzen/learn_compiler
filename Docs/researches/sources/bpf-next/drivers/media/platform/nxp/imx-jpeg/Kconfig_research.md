# Research: sources/bpf-next/drivers/media/platform/nxp/imx-jpeg/Kconfig

Source group: `group-002192-356d584e3a95`
Grouped report: `Docs/researches/groups/group-002192-356d584e3a95_research.md`

## `sources/bpf-next/drivers/media/platform/nxp/imx-jpeg/Kconfig`
- **Purpose:** Kconfig entry for the i.MX8 JPEG encoder/decoder V4L2 mem2mem driver.
- **Important symbols/config:** `VIDEO_IMX8_JPEG` is tristate; depends on `V4L_MEM2MEM_DRIVERS`, `ARCH_MXC || COMPILE_TEST`, and `VIDEO_DEV`; selects `VIDEOBUF2_DMA_CONTIG`, `V4L2_MEM2MEM_DEV`, and `V4L2_JPEG_HELPER`.
- **Dependencies:** The `V4L2_JPEG_HELPER` select matches the heavy use of JPEG header parsing in the driver.
- **Integration role:** Build-time gate for the JPEG codec block.
- **Risks:** Single top-level symbol covers both encode and decode variants; mode selection is runtime/DT-driven, not Kconfig-split.
- **Study notes:** The help text calls out both encoder and decoder support on i.MX8 QXP/QM.
