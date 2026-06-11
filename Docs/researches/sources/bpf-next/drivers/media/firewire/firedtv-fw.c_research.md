# Research: sources/bpf-next/drivers/media/firewire/firedtv-fw.c

Source group: `group-002128-f13df4ed3661`
Grouped report: `Docs/researches/groups/group-002128-f13df4ed3661_research.md`

## `sources/bpf-next/drivers/media/firewire/firedtv-fw.c`
- Purpose: FireWire transport/backend for FireDTV: node transactions, isochronous MPEG-TS reception, FCP response handling, and device probe/remove.
- Important symbols: `node_req()` wraps `fw_run_transaction`; exported `fdtv_lock/read/write`; ISO constants and `struct fdtv_ir_context`; `handle_iso()` strips CIP/MPEG-TS headers and feeds packets into `dvb_dmx_swfilter_packets`; `handle_fcp()` routes incoming FCP responses to matching `firedtv`; `node_probe()` creates and registers a device instance.
- Dependencies: Linux FireWire core, DMA-backed ISO buffers, DVB demux software filter, `firedtv` protocol functions.
- Integration role: physical transport layer under the AV/C and DVB logic.
- Risks: FCP routing depends on generation/node_id matching and subunit heuristics; ISO receive path assumes fixed header sizes and packet packing; no explicit backpressure beyond requeueing; point-to-point resource allocation at IRM is still marked FIXME.
- Study notes: this file owns module init/exit and the IEEE1394 ID table, so it is the true module entry point.
