# Research: sources/bpf-next/drivers/media/rc/ttusbir.c

Source group: `group-002233-ed6df311584e`
Grouped report: `Docs/researches/groups/group-002233-ed6df311584e_research.md`

## `sources/bpf-next/drivers/media/rc/ttusbir.c`
- Purpose: USB isochronous raw IR receiver for TechnoTrend hardware with a bulk-controlled activity LED.
- Important symbols: `NUM_URBS`, per-sample timing constants `US_PER_BYTE`/`US_PER_BIT`, `struct ttusbir`, LED handlers, and IR decode path `ttusbir_process_ir_data()`.
- Receive path: each 128-byte isoch buffer is treated as 128 samples, one bit per sample-byte; `0xfe` means silence, `0x00` means pulse, mixed values indicate one edge within the byte and are split into two events. Events are fed through `ir_raw_event_store_with_filter()` and handled only if something changed.
- LED path: brightness changes update a 5-byte bulk command buffer and submit a bulk URB asynchronously; `ttusbir_set_led()` uses `led_complete` to prevent URB reuse races.
- Integration role: probe finds an alternate setting with one 0x20 bulk-out and one 0x10 isoch-in endpoint, allocates 4 isoch URBs plus one bulk URB, registers an `RC_DRIVER_IR_RAW` device with map `RC_MAP_TT_1500`, then submits all receive URBs.
- Dependencies: USB alternate-setting inspection, isochronous URBs, LED classdev, and raw rc-core.
- Risks: `if (!tt || !rc || buffer)` in probe appears inverted and would treat successful `buffer` allocation as failure; if literal, probe never succeeds. Timing accuracy is bounded by bit corruption assumptions noted in the comment.
- Study notes: the decode comment about bit 0 garbage is central to understanding why `v = buf[i] & 0xfe` and why reported resolution is `2 * US_PER_BIT`, not `US_PER_BIT`.
