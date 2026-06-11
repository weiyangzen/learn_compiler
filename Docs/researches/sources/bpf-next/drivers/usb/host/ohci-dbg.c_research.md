# Research: sources/bpf-next/drivers/usb/host/ohci-dbg.c

Source group: `group-003434-1ec109050a06`
Grouped report: `Docs/researches/groups/group-003434-1ec109050a06_research.md`

## `sources/bpf-next/drivers/usb/host/ohci-dbg.c`
- Purpose: debugfs-backed diagnostics for OHCI, dumping controller registers, root-hub status, async/periodic schedules, and TD/ED internals for live inspection.
- Important symbols/config: `ohci_dump_status()`, `ohci_dump_roothub()`, `ohci_dump_ed()`, and `ohci_dump_td()` decode hardware/software state; `struct debug_buffer` owns one lazily filled page per opened debug file; `create_debug_files()` exposes `async`, `periodic`, and `registers`.
- Dependencies: generic OHCI register helpers/types, `debugfs`, VFS file operations, and page allocation helpers; this is diagnostic code rather than transport logic.
- Integration role: intended to be called by the main OHCI core to create/remove per-bus debugfs nodes; the file operations snapshot current scheduler/register state for userspace readers.
- Risks: debug output is inherently racy relative to live hardware; some dumps hold the controller spinlock while formatting; periodic schedule deduplication is capped (`DBG_SCHED_LIMIT`), so very large schedules may be partially summarized.
- Study notes: this file is a good reference for understanding OHCI ED/TD fields and scheduler structure; `show_list()` and `fill_periodic_buffer()` are especially useful for mapping in-memory queue topology.
