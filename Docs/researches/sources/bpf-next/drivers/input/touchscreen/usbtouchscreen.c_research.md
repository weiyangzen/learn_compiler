# Research: sources/bpf-next/drivers/input/touchscreen/usbtouchscreen.c

Source group: `group-002037-3d93abffb902`
Grouped report: `Docs/researches/groups/group-002037-3d93abffb902_research.md`

## `sources/bpf-next/drivers/input/touchscreen/usbtouchscreen.c`
- Purpose: large generic USB touchscreen driver supporting many unrelated vendor protocols behind a shared `usbtouch_device_info` abstraction.
- Important symbols/config: module params `swap_xy` and `hwcalib_xy`; `struct usbtouch_device_info` provides protocol hooks (`get_pkt_len`, `read_data`, `alloc/init/exit`, `irq_always`); `usbtouch_process_pkt()` performs common reporting; `usbtouch_process_multi()` handles variable-length packet streams when `MULTI_PACKET` is enabled; `usbtouch_probe()` builds the URB/input device and dispatches to per-device hooks.
- Dependencies: USB core, USB input helpers, autosuspend/PM, optional sysfs group for 3M firmware revision, and many `CONFIG_TOUCHSCREEN_USB_*` feature guards controlling compiled protocol tables.
- Integration role: one module binds many USB IDs, normalizes them into a common single-touch input model with optional pressure, and keeps always-on URBs for devices marked `irq_always`.
- Risks/study notes: protocol diversity is the main complexity/risk; packet parsers are all custom and conditionally compiled, `irq_always` trades bandwidth for device liveness, and some devices expose only partial semantics despite being funneled through one shared reporting path.
