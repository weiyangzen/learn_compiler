# Research: sources/bpf-next/drivers/usb/class/usbtmc.c

Source group: `group-003402-9d0a4aa93531`
Grouped report: `Docs/researches/groups/group-003402-9d0a4aa93531_research.md`

## `sources/bpf-next/drivers/usb/class/usbtmc.c`
- Purpose: character-driver implementation of the USB Test & Measurement Class, exposing USBTMC/USB488 instruments through `usbtmc%d` device nodes with `read`, `write`, `poll`, `fasync`, and many `ioctl`s.
- Important symbols: `USBTMC_API_VERSION`, `usbtmc_device_data`, `usbtmc_file_data`, `fops`, `usbtmc_driver`, and the request helpers for CLEAR / ABORT / STATUS BYTE / TRIGGER / generic async bulk I/O. `bTag`, `bTag_last_write`, and `bTag_last_read` track protocol sequencing and abortability.
- Dependencies/config: relies on USB core APIs (`usb_control_msg`, `usb_bulk_msg[_killable]`, URBs, anchors, interface registration), UAPI in `<linux/usb/tmc.h>`, and USB class matching via `USB_INTERFACE_INFO(USB_CLASS_APP_SPEC, 3, x)`.
- Integration role: probe discovers bulk and optional interrupt-in endpoints, reads class capabilities, registers a USB class device, then mediates per-open state for timeouts, SRQ handling, async read/write queues, and disconnect/suspend/reset recovery.
- Risks: concurrency is dense (`io_mutex`, `dev_lock`, `err_lock`, wait queues, anchors, atomic flags); protocol correctness depends on strict `bTag` handling and short-packet semantics; user-pointer copying and async completion paths are easy places for regressions; disconnect/zombie handling must stay consistent with open file references and interrupt URB lifetime.
- Study notes: read this as three layers: lifetime/open-close, protocol control requests, and bulk data plane. The most important paths are `usbtmc_read`, `usbtmc_write`, `usbtmc_generic_read`, `usbtmc_generic_write`, `usbtmc_ioctl`, and `usbtmc_interrupt`.
