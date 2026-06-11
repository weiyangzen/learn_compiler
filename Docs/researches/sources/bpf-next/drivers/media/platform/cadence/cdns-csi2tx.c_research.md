# Research: sources/bpf-next/drivers/media/platform/cadence/cdns-csi2tx.c

Source group: `group-002182-97a4394f1639`
Grouped report: `Docs/researches/groups/group-002182-97a4394f1639_research.md`

## `sources/bpf-next/drivers/media/platform/cadence/cdns-csi2tx.c`
- Purpose: V4L2 subdevice driver for the Cadence CSI-2 TX controller, modeled as one multiplexed source pad and up to four sink stream pads.
- Important symbols: `struct csi2tx_priv` stores lane config, clocks, pad formats, and variant ops; `struct csi2tx_vops` abstracts D-PHY setup differences between CSI2TX v1.3 and v2.1; `csi2tx_formats[]` only exposes `UYVY8_1X16` and `RGB888_1X24`.
- Streaming/configuration flow: `csi2tx_start()` resets the block, enters configuration mode, runs the variant-specific D-PHY setup, then scans enabled media links to program static DT/bytes-per-line/max-line-number/fill-level for each stream; `csi2tx_stop()` asserts config+reset again.
- Media integration: simple pad format handling on sink pads only; all sink pads keep independent stored `v4l2_mbus_framefmt`, but the source pad itself does not expose a per-stream format model.
- Dependencies: platform MMIO, V4L2 subdev/media entity APIs, OF endpoint parsing for CSI-2 data lanes, and `mipi-csi2.h` for data type constants.
- Risks/study notes: there is no async notifier or remote-source coordination here; the driver assumes upper layers manage graph correctness. The comment notes that using stream ID as CSI-2 DT selector is wrong but unavoidable with current V4L2 abstractions. `esc_clk` and `pixel_clk[]` are acquired but not visibly used in the start/stop path.
