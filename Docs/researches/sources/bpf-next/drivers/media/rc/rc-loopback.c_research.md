# Research: sources/bpf-next/drivers/media/rc/rc-loopback.c

Source group: `group-002233-ed6df311584e`
Grouped report: `Docs/researches/groups/group-002233-ed6df311584e_research.md`

## `sources/bpf-next/drivers/media/rc/rc-loopback.c`
- Purpose: virtual `rc-core` loopback driver for testing raw transmit/receive behavior without real hardware.
- Important symbols: `struct loopback_dev`, RX mask flags `RXMASK_NARROWBAND`/`RXMASK_WIDEBAND`, and callbacks for TX mask/carrier/duty/range, idle, wideband mode, carrier reporting, and wakeup filtering.
- Core behavior: `loop_tx_ir()` validates carrier range and RX mask, replays the TX pulse/space buffer back into `ir_raw_event_store_with_filter()`, optionally emits a `carrier_report`, then appends a fake silence of `dev->timeout` and calls `ir_raw_event_handle()`.
- Integration role: module init allocates `RC_DRIVER_IR_RAW`, enables all IR decoders and all wakeup encoders, and exposes rich rc-core control points for exercising protocol switching, wake filters, and looped-back raw streams.
- Dependencies: `rc-core` raw store/encode helpers and standard module lifecycle APIs.
- Risks: global singleton `loopdev` means one shared virtual device; timing is synthetic rather than wall-clock accurate; long pulses deliberately trigger `ir_raw_event_overflow()`.
- Study notes: `loop_set_wakeup_filter()` is useful because it exercises `ir_raw_encode_scancode()` end-to-end and loops the encoded wake sequence straight back into the raw path.
