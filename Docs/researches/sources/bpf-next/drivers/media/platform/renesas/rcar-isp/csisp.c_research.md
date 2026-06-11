# Research: sources/bpf-next/drivers/media/platform/renesas/rcar-isp/csisp.c

Source group: `group-002202-7d4f2e6b5ce8`
Grouped report: `Docs/researches/groups/group-002202-7d4f2e6b5ce8_research.md`

## `sources/bpf-next/drivers/media/platform/renesas/rcar-isp/csisp.c`
- Purpose: V4L2 subdevice driver for the Renesas ISP “channel selector” block, intentionally limited to routing/format-mode programming despite hardware having richer ISP capabilities.
- Important symbols: `struct rcar_isp` is device state; `rcar_isp_formats[]` maps media bus code to CSI-2 datatype and ISP processing mode; `risp_start()` powers the block, selects CSI input, configures channel selector tables, programs processing mode, and enables the upstream stream.
- Configuration/data: 1 sink pad plus 8 source pads (`RCAR_ISP_NUM_PADS`); DT parsing probes endpoint ID 0 or 1 to decide `csi_input`; all pads share the same propagated format.
- Dependencies/integration: depends on runtime PM, reset control, DT graph, V4L2 async notifier, and an upstream CSI-2 subdevice. Downstream, VIN instances link to ISP source pads immutably.
- Integration role: sits between CSI-2 and VIN on Gen4-style systems, effectively exposing 8 demuxed outputs from one sink while keeping upstream streaming single-stream.
- Risks: stream control also only accepts `source_streams_mask == 1`; the selector programs all four VCs with the same datatype and processing mode, so mixed-format routing is not represented. More advanced ISP features are explicitly unsupported.
- Study notes: the key behavior is in `risp_start()` and `risp_parse_dt()`. Compare its format table with the CSI-2 and VIN tables to see the intended compatible path.
