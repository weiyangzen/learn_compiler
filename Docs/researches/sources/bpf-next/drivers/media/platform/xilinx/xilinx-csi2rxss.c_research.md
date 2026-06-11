# Research: sources/bpf-next/drivers/media/platform/xilinx/xilinx-csi2rxss.c

Source group: `group-002227-230147aa7b5c`
Grouped report: `Docs/researches/groups/group-002227-230147aa7b5c_research.md`

## `sources/bpf-next/drivers/media/platform/xilinx/xilinx-csi2rxss.c`
- Purpose: V4L2 subdevice driver for Xilinx MIPI CSI-2 RX Subsystem, exposing one sink and one source pad and controlling CSI receiver registers, clocks, reset GPIO, interrupts, and DT-derived format/lane configuration.
- Important symbols/deps: register map macros (`XCSI_*`), event table `xcsi2rxss_events`, datatype↔mbus LUT `xcsi2dt_mbus_lut`, state struct `xcsi2rxss_state`, stream control (`xcsi2rxss_start_stream/stop_stream/s_stream`), format ops, IRQ handler, OF parser requiring `xlnx,csi-pxl-format`, `xlnx,vfb`, optional `xlnx,en-csi-v2-0`, `xlnx,en-vcx`, `xlnx,en-active-lanes`; uses `xilinx-vip.h`, V4L2 async, media graph, bulk clocks, GPIO reset.
- Integration/risk/study notes: format negotiation is constrained by fixed hardware datatype, with RAW8 treated specially; start order is core enable → soft reset → IRQ enable → upstream `s_stream(1)`. Risks: error path does not obviously guard `state->rsubdev` against NULL before `v4l2_subdev_call`, SLBF interrupt forcibly disables the core and requires a later hard reset, and supported datatype/mbus mappings are partial (`0` entries for unsupported codes).
