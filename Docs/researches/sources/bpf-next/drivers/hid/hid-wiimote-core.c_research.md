# Research: sources/bpf-next/drivers/hid/hid-wiimote-core.c

Source group: `group-001868-b3919bb501b0`
Grouped report: `Docs/researches/groups/group-001868-b3919bb501b0_research.md`

## `sources/bpf-next/drivers/hid/hid-wiimote-core.c`
- Purpose: Main transport/protocol engine for Wii/Wii U peripherals over Bluetooth HID, including command queueing, synchronous memory/register transactions, device/extension detection, hotplug state management, sysfs control points, and report dispatch.
- Important symbols: `wiimote_hid_send()`, `wiimote_queue_worker()`, and `wiimote_queue()` implement an output FIFO; `select_drm()` and `wiiproto_req_*()` encode the Wii data-report mode protocol; `wiimote_cmd_*()` callers implement synchronous register/memory accesses; `handlers[]` maps report IDs and payload sizes to parser callbacks.
- Dependencies: Strongly coupled to `hid-wiimote.h` state/layout definitions and to module tables/callbacks from `hid-wiimote-modules.c`; optional debugfs hookup goes through `wiidebug_init()/deinit()`. Also depends on HID/input/workqueue/timer/completion primitives.
- Integration role: Central coordinator. It decides device type, loads/unloads feature modules, forwards incoming payload fragments to module callbacks (`in_keys`, `in_accel`, `in_ir`, `in_ext`, `in_mp`), and exposes sysfs attributes `extension` and `devtype`.
- Concurrency/state model: `state.lock` protects protocol flags and in-flight command state; `state.sync` serializes synchronous commands; output reports are decoupled through a workqueue-backed ring buffer; timer/work items drive Motion Plus polling and hotplug recovery.
- Risks/study notes: State transitions are complex and heuristic-heavy, especially around Motion Plus passthrough, extension hotplug, and DRM selection. `wiimote_hid_event()` matches handlers with `h->size < size`, not equality, so behavior relies on report lengths always exceeding payload-size entries by one byte for the report ID. Probe error paths also manually free `wdata->ir`/`accel`, implying partial-init cleanup assumptions worth checking against future changes.
