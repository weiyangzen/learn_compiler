# Research: sources/bpf-next/drivers/net/wireless/ralink/rt2x00/rt2x00usb.c

Source group: `group-002852-9f3898eb15a0`
Grouped report: `Docs/researches/groups/group-002852-9f3898eb15a0_research.md`

## `sources/bpf-next/drivers/net/wireless/ralink/rt2x00/rt2x00usb.c`
- Purpose: generic USB transport for rt2x00 devices: vendor control requests, synchronous/asynchronous register access, URB-based TX/RX queue kicking, queue flushing/watchdog, endpoint discovery, and USB probe/disconnect.
- Important symbols: `rt2x00usb_vendor_request*()` implement control transfers with retry/error heuristics. `rt2x00usb_register_read_async()` submits anchored control URBs with a callback-driven rearm option. `rt2x00usb_kick_queue()` dispatches TX or RX URBs over queue entries. `rt2x00usb_flush_queue()` and `rt2x00usb_watchdog()` recover from stuck communication. `rt2x00usb_initialize()` finds endpoints and allocates per-entry URBs; `rt2x00usb_probe()` wires the transport into `rt2x00lib_probe_dev()`.
- Dependencies: Linux USB core, workqueues, timers, `kfifo`, rt2x00 queue/lib helpers, and USB-private queue entry structs from `rt2x00usb.h`.
- Integration role: this file is the shared transport backend for USB rt2x00 chip drivers; device-specific drivers supply queue sizing, register definitions, and status handling.
- Risks: error handling eventually clears `DEVICE_STATE_PRESENT` after repeated protocol failures, which is aggressive but intentional. TX completion often reports `TXDONE_UNKNOWN` because USB transport completion only proves upload, not air success. `rt2x00usb_work_rxdone()` assigns `skbdesc->desc` to a stack buffer `rxd[32]`; this is safe only if downstream RX processing consumes it synchronously. Endpoint fallback copies one TX endpoint to remaining queues when hardware exposes fewer bulk-out endpoints.
- Study notes: follow `rt2x00usb_interrupt_txdone()` and `rt2x00usb_work_txdone()` together; USB transport splits “URB completed” from “report status upward”. Also note the explicit anchored-URB cleanup in uninitialize/probe unwind paths.
