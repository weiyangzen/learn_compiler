# Research: sources/bpf-next/drivers/usb/usbip/usbip_event.c

Source group: `group-003466-0a7c709ecda3`
Grouped report: `Docs/researches/groups/group-003466-0a7c709ecda3_research.md`

## `sources/bpf-next/drivers/usb/usbip/usbip_event.c`
- Purpose: central single-threaded event handler for USB/IP device shutdown/reset/unusable transitions.
- Important symbols: global `event_list`, per-device `ud->event` bitmask, `usbip_event_add()`, `usbip_start_eh()`, `usbip_stop_eh()`, and `event_handler()` workqueue callback.
- Dependencies: workqueue API, list/spinlock primitives, `usbip_common.h`.
- Integration role: all roles enqueue device events here instead of performing teardown/reset inline from IRQ/socket contexts.
- Risks: one global single-threaded workqueue serializes all USB/IP event handling, which simplifies races but can delay unrelated devices; duplicate suppression is per-device by scanning `event_list`.
- Study notes: `worker_context` lets code detect “am I running inside the event handler?” via `usbip_in_eh()`; `USBIP_EH_BYE` is treated specially so stop waits only for the remaining bits to drain.
