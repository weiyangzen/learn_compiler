# Research: sources/bpf-next/drivers/usb/serial/symbolserial.c

Source group: `group-003457-fc869dd70d99`
Grouped report: `Docs/researches/groups/group-003457-fc869dd70d99_research.md`

## `sources/bpf-next/drivers/usb/serial/symbolserial.c`
- Purpose: interrupt-only driver for a Symbol USB barcode scanner that exposes scanner data as serial input.
- Important symbols: `symbol_private` tracks `throttled` and `actually_throttled`; `symbol_int_callback()` strips the device’s 1-byte length header and resubmits the interrupt URB unless throttled.
- Dependencies/integration: integrates through `read_int_callback`, `open/close`, and tty throttle/unthrottle hooks; there is no custom write path.
- Risks: throttle is binary and only affects URB resubmission, so flow control is coarse. Packets shorter than the 1-byte header are dropped as “short packet”.
- Study notes: very small driver; main value is understanding the throttle pattern around interrupt endpoints.
