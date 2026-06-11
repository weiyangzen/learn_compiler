# Research: sources/bpf-next/drivers/staging/media/imx/imx6-mipi-csi2.c

Source group: `group-003334-0dc19af80255`
Grouped report: `Docs/researches/groups/group-003334-0dc19af80255_research.md`

## `sources/bpf-next/drivers/staging/media/imx/imx6-mipi-csi2.c`
- Purpose: i.MX6 MIPI CSI-2 receiver subdevice with one sink pad and four virtual-channel source pads, plus D-PHY bring-up and CSI2IPU gasket programming.
- Key symbols: `struct csi2_dev` tracks clocks, register base, async-bound remote sensor pad, lane count, stream refcount, and which output pads are linked. Register helpers include `csi2_enable()`, `csi2_set_lanes()`, and `dw_mipi_csi2_phy_write()`.
- Startup sequence: `csi2_start()` follows the documented D-PHY/CSI2 bring-up order: enable pixel clock, init gasket and D-PHY tuning from `V4L2_CID_LINK_FREQ`, determine active lane count from remote mbus config, deassert resets, wait for LP-11, start upstream stream, and wait for active clock lane.
- Graph/format behavior: `csi2_link_setup()` allows one upstream source and tracks enable state for each VC output pad. `csi2_set_fmt()` mirrors the single active input format to all output pads and refuses changes while streaming.
- Dependencies/integration: async-registers against the remote sensor endpoint; common i.MX media code later links this CSI2 receiver to CSI or CSI mux entities. Uses three clocks (`ref`, `dphy`, `pix`) and direct MMIO register programming.
- Risks/study notes: the driver tolerates LP-11 timeout with warnings rather than failing, explicitly hinting at upstream sensor-driver bugs. There is no visible data-type routing per output VC beyond mirrored pads; study actual link topology together with CSI mux code if channel routing matters.
