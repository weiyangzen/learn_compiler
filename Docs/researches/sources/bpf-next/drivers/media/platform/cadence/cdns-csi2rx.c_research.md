# Research: sources/bpf-next/drivers/media/platform/cadence/cdns-csi2rx.c

Source group: `group-002182-97a4394f1639`
Grouped report: `Docs/researches/groups/group-002182-97a4394f1639_research.md`

## `sources/bpf-next/drivers/media/platform/cadence/cdns-csi2rx.c`
- Purpose: V4L2 subdevice driver for the Cadence CSI-2 RX controller, exposing one sink pad and up to four source stream pads.
- Important symbols: `struct csi2rx_priv` holds clocks, resets, D-PHY, lane map, per-stream pixels-per-clock, event counters, and async-bound source state; `formats[]` maps supported media-bus codes to bpp and max output PPC; `cdns_csi2rx_negotiate_ppc()` is exported for downstream modules.
- Start/stop path: `csi2rx_start()` enables clocks/resets, configures lane maps and optional external D-PHY, statically maps VC0 to all output streams, programs per-stream FIFO/PPC, then starts the remote source subdev; `csi2rx_stop()` reverses that and polls stream-stop readiness.
- Media integration: async notifier binds a remote source and creates an immutable link; formats are 1:1 propagated from sink to all sources; `s_stream` is reference-counted so multiple users share one controller instance.
- Error handling: optional `error_irq` increments named counters for CRC/ECC/packet/overflow conditions, surfaced through `log_status`.
- Risks/study notes: only CSI-2 D-PHY is accepted in DT parsing; internal D-PHY presence is detected but explicitly unsupported without an external PHY object. Stream-to-virtual-channel mapping is static and not dynamic. The unused-lane mapping logic computes an unused lane index but programs `i + 1`, which is worth close review.
