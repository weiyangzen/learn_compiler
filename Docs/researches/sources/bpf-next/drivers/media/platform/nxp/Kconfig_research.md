# Research: sources/bpf-next/drivers/media/platform/nxp/Kconfig

Source group: `group-002192-356d584e3a95`
Grouped report: `Docs/researches/groups/group-002192-356d584e3a95_research.md`

## `sources/bpf-next/drivers/media/platform/nxp/Kconfig`
- **Purpose:** Top-level Kconfig menu for NXP media platform drivers, grouping bridge/subdev drivers and mem2mem engines.
- **Important symbols/config:** Defines `VIDEO_IMX7_CSI`, `VIDEO_IMX8MQ_MIPI_CSI2`, `VIDEO_IMX_MIPI_CSIS`, `VIDEO_IMX_PXP`, and `VIDEO_MX2_EMMAPRP`; includes subordinate Kconfig files for `imx8-isi`, `dw100`, and `imx-jpeg`.
- **Dependencies:** Most entries depend on `VIDEO_DEV` plus SoC or `COMPILE_TEST`; mem2mem drivers additionally depend on `V4L_MEM2MEM_DRIVERS`. Several options select `MEDIA_CONTROLLER`, `V4L2_FWNODE`, `VIDEO_V4L2_SUBDEV_API`, `VIDEOBUF2_DMA_CONTIG`, or `V4L2_MEM2MEM_DEV`.
- **Integration role:** This file is the build-time switchboard deciding which NXP media blocks appear in the kernel configuration and which support libraries are pulled in automatically.
- **Risks:** Hidden integration expectations come from `select`: enabling a driver can silently pull media-controller and vb2 backends. `source` lines mean subtree options are mandatory parts of this menu layout.
- **Study notes:** The split between capture/bridge drivers and mem2mem drivers matches the code subset here: `imx-mipi-csis` is a subdev bridge, while `dw100` and `imx-jpeg` are mem2mem V4L2 devices.
