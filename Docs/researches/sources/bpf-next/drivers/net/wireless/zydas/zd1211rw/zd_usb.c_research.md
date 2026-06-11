# Research: sources/bpf-next/drivers/net/wireless/zydas/zd1211rw/zd_usb.c

Source group: `group-002920-d1d2cc71e9db`
Grouped report: `Docs/researches/groups/group-002920-d1d2cc71e9db_research.md`

## `sources/bpf-next/drivers/net/wireless/zydas/zd1211rw/zd_usb.c`
- Purpose: USB transport layer for probe/reset/disconnect, firmware upload, interrupt URBs, RX/TX URBs, register read/write requests, RF serial writes, and stall recovery.
- Important symbols: `usb_ids[]`, `upload_firmware()`, `zd_usb_enable_int()/disable_int()`, `rx_urb_complete()`, `tx_urb_complete()`, `zd_usb_ioread16v()`, async `zd_usb_iowrite16v_*()`, `zd_usb_rfwrite()`, `probe()`, `pre_reset()/post_reset()`.
- Dependencies/integration: binds to Linux USB core and firmware loader, hands RX/TX/interrupt events to `zd_mac`, and exposes the chip-facing register/RF access primitives used by `zd_chip`.
- Risks: interrupt handling multiplexes register-read completions, retry-failed notices, and `CR_INTERRUPT` notifications; RX fragmentation/merged-frame handling is heuristic; many timeout paths escalate to reset; firmware version mismatch has a special alternate upload flow.
- Study notes: preinit MAC address read works before full firmware load via `zd_usb_read_fw()`; TX uses URB watermarks plus a watchdog reset; read-reg requests rely on an interrupt completion path and retry up to 20 times if overridden by unrelated firmware interrupts.
