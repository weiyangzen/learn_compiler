# Research: sources/bpf-next/drivers/media/platform/nxp/imx-mipi-csis.c

Source group: `group-002192-356d584e3a95`
Grouped report: `Docs/researches/groups/group-002192-356d584e3a95_research.md`

## `sources/bpf-next/drivers/media/platform/nxp/imx-mipi-csis.c`
- **Purpose:** V4L2 subdevice driver for the Samsung/NXP CSIS MIPI CSI-2 receiver used on i.MX7/i.MX8. It handles format propagation, async sensor binding, CSI-2/D-PHY programming, interrupt/event accounting, debugfs, and runtime PM.
- **Important symbols/config:** Large register/bitfield block defines the hardware ABI; `mipi_csis_formats[]` maps mbus codes to output codes, CSI-2 data types, and sample widths; `mipi_csis_calculate_params()` derives `hs_settle`/`clk_settle` from upstream link frequency; `mipi_csis_subdev_ops`, notifier ops, and media entity ops implement subdev/media-controller integration.
- **Dependencies:** Depends on V4L2 subdev/media-controller frameworks, async notifier/fwnode parsing, MIPI CSI-2 helpers, bulk clocks, optional regulator/reset for v3.3 PHY, runtime PM, and upstream sensor link-frequency reporting.
- **Integration role:** Acts as a bridge entity with one sink and one source pad, translating sink media-bus formats into CSIS register programming and propagating stream control to the remote sensor subdev. Frame-start IRQs are converted into `V4L2_EVENT_FRAME_SYNC`.
- **Risks:** Format handling is intentionally non-transcoding; source format mirrors sink except for unpacking/output code differences. JPEG is forcibly mapped to CSI-2 RAW8 due to quad-pixel limitations, which is a hardware/workaround constraint rather than generic JPEG transport support. Parameter calculation fails if upstream link frequency is unavailable or lane rate falls outside 80 MHz to 1.5 GHz. The debug override fields are `u32` initialized to `UINT_MAX`; the `< 0xff` / `< 4` checks are deliberate sentinels.
- **Study notes:** Trace stream bring-up through `mipi_csis_s_stream()` -> `mipi_csis_calculate_params()` -> `mipi_csis_start_stream()`. Async graph binding in `mipi_csis_async_register()` is important for understanding how the remote sensor pad becomes `csis->source`.
