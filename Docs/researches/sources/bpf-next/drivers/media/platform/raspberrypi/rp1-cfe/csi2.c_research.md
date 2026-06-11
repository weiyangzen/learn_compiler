# Research: sources/bpf-next/drivers/media/platform/raspberrypi/rp1-cfe/csi2.c

Source group: `group-002201-84d0a45812c1`
Grouped report: `Docs/researches/groups/group-002201-84d0a45812c1_research.md`

## `sources/bpf-next/drivers/media/platform/raspberrypi/rp1-cfe/csi2.c`
- Purpose: RP1 CSI-2 DMA/bridge subdevice implementation. It programs RX channels, DMA addresses, optional remap/compression modes, routing, and IRQ/error handling.
- Important symbols: register definitions, `csi2_isr()`, `csi2_set_buffer()`, `csi2_set_compression()`, `csi2_start_channel()`, `csi2_stop_channel()`, `csi2_open_rx()`, `csi2_close_rx()`, and the subdev state/routing ops (`csi2_init_state()`, `csi2_pad_set_fmt()`, `csi2_set_routing()`).
- Dependencies: `dphy.*`, shared `cfe` format helpers, debugfs, runtime PM, tracepoints, and vb2 DMA address helpers.
- Integration role: exposes the CSI-2 receiver as a stream-aware subdevice feeding video nodes directly or the FE input. It also owns error accounting and debugfs dumps.
- Risks/study notes: buffer programming writes address/stride/length in 16-byte units (`>> 4`), so alignment assumptions are hardware-visible. Source-pad format changes are tightly constrained to sink code, 16-bit remap, or compressed remap only. Error tracking is off unless `track_csi2_errors` module param is enabled.
