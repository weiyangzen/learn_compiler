# Research: sources/bpf-next/drivers/usb/core/of.c

Source group: `group-003405-8fc9e7817a94`
Grouped report: `Docs/researches/groups/group-003405-8fc9e7817a94_research.md`

## `sources/bpf-next/drivers/usb/core/of.c`
- Purpose: Open Firmware / device-tree lookup helpers for USB devices, interfaces, and port connect policy.
- Important symbols: `usb_of_get_device_node()`, `usb_of_get_interface_node()`, `usb_of_has_combined_node()`, `usb_of_get_connect_type()`.
- Dependencies: OF core, OF graph helpers, and USB descriptor fields. `usb_of_get_connect_type()` combines graph presence and child `reg` nodes to classify ports as `HOT_PLUG`, `HARD_WIRED`, `NOT_USED`, or `UNKNOWN`.
- Integration role: feeds usbcore’s device/interface `of_node` assignment and per-port `connect_type`, which later affects port power-management policy and device instantiation.
- Risks: combined-node detection is intentionally narrow: device node must exist, class must be per-interface or hub, config count must be 1, and interface count must be 1. Anything outside that falls back to per-interface node lookup.
- Study notes: the `UNKNOWN` vs `NOT_USED` distinction matters: absence of any OF port description means “unknown”, while having OF data that omits a specific port marks it unused.
