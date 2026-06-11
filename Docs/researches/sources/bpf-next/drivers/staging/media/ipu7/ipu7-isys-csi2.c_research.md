# Research: sources/bpf-next/drivers/staging/media/ipu7/ipu7-isys-csi2.c

Source group: `group-003338-2eb20bddb025`
Grouped report: `Docs/researches/groups/group-003338-2eb20bddb025_research.md`

## `sources/bpf-next/drivers/staging/media/ipu7/ipu7-isys-csi2.c`
- Purpose: V4L2 subdev implementation for one CSI-2 receiver port, including format/crop behavior, per-port stream enable/disable, PHY power sequencing, event subscription, and remote CSI-2 frame descriptor lookup.
- Important symbols: `csi2_supported_codes[]` is the local mbus whitelist; `ipu7_isys_csi2_enable_stream()`/`disable_stream()` perform hardware sequencing; `ipu7_isys_csi2_enable_streams()`/`disable_streams()` bridge V4L2 stream operations to the remote sensor subdev.
- Dependencies: media graph helpers, V4L2 subdev routing/state APIs, `ipu7_isys_subdev_*` helpers, PHY helpers from `ipu7-isys-csi-phy.h`, and register macros from `ipu7-isys-csi2-regs.h`.
- Integration role: this is the media-graph bridge between external sensors and internal video nodes; it programs legacy IRQs, configures adapter input mode, and exposes SOF events via `V4L2_EVENT_FRAME_SYNC`.
- Risks: stream-mask handling only finds the first set bit, so multi-bit `streams_mask` is effectively treated as one stream; `stream_count` is reference-like but not explicitly locked here; IRQ sync masks are currently zero in the register header, so legacy sync IRQ enable paths may be placeholders depending on platform.
- Study notes: Bayer cropping is vertical-only and updates output Bayer order via `ipu7_isys_convert_bayer_order()`; `ipu7_isys_csi2_get_remote_desc()` is the key place where sensor-provided VC/DT metadata is translated into local stream queue fanout.
