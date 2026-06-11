# Research: sources/bpf-next/drivers/media/platform/nxp/imx8-isi/imx8-isi-pipe.c

Source group: `group-002194-9cdf68ff8e96`
Grouped report: `Docs/researches/groups/group-002194-9cdf68ff8e96_research.md`

## `sources/bpf-next/drivers/media/platform/nxp/imx8-isi/imx8-isi-pipe.c`
Purpose: ISI pipeline subdevice for capture path media-bus negotiation, crop/compose handling, channel enable/disable, IRQ dispatch, and pipe resource lifecycle.

Important symbols/configuration: `mxc_isi_bus_formats[]` maps sink/source media-bus codes to internal encoding classes (`YUV`, `RGB`, `RAW`); `mxc_isi_pipe_enable()` resolves the active crossbar input, reads sink/source/crop/compose state, and calls `mxc_isi_channel_config()` plus `v4l2_subdev_enable_streams()` on the crossbar; `mxc_isi_pipe_set_fmt()` clamps sink width based on whether an adjacent channel exists for chaining and propagates format/crop/compose between pads; `mxc_isi_pipe_set_selection()` enforces source-only crop and sink-only compose.

Dependencies/integration: Depends on crossbar routing state, `imx8-isi-regs.h` IRQ bits, and core channel helpers. It is the bridge between upstream subdev routing and downstream capture video node configuration.

Risks: Multiple state propagations are implicit; sink/source format, crop, and compose must stay coherent or `mxc_isi_pipe_enable()` will program mismatched geometry. IRQ handler only logs overflow/write errors and delegates frame-complete handling via `pipe->irq_handler`, so recovery policy lives elsewhere.

Study notes: The bus format table is the key compatibility contract: RAW must preserve code, while RGB/YUV may convert to fixed 24-bit source codes.
