# Research: sources/bpf-next/drivers/usb/core/devices.c

Source group: `group-003402-9d0a4aa93531`
Grouped report: `Docs/researches/groups/group-003402-9d0a4aa93531_research.md`

## `sources/bpf-next/drivers/usb/core/devices.c`
- Purpose: generates the textual USB topology/device dump used by the usbfs/debugfs `devices` view.
- Important symbols: formatting strings, `class_decode`, descriptor dump helpers, recursive `usb_device_dump()`, and `usb_device_read()`. Exported fops are `usbfs_devices_fops`.
- Dependencies/config: depends on parsed device/config/interface/endpoint structures, USB bus registry (`usb_bus_idr`), and `usb_decode_interval()`.
- Integration role: read-only inspection surface for userspace/debugging, traversing root hubs and children while holding per-device locks during formatting.
- Risks: output is best-effort and truncated to a temporary two-page buffer per device; recursion depth is capped by `MAX_TOPO_LEVEL`; visible contents include manufacturer/product and optionally serial number.
- Study notes: useful as a compact map of how usbcore represents parsed topology. It is formatting-heavy, not control-path logic.
