# Research: sources/bpf-next/drivers/usb/storage/debug.h

Source group: `group-003458-1917c346f7ea`
Grouped report: `Docs/researches/groups/group-003458-1917c346f7ea_research.md`

## `sources/bpf-next/drivers/usb/storage/debug.h`
- Purpose: debug API surface with compile-time elision when verbose storage debugging is disabled.
- Important symbols: under `CONFIG_USB_STORAGE_DEBUG`, declares `usb_stor_show_command()`, `usb_stor_show_sense()`, `usb_stor_dbg()`, and `US_DEBUG(x)` passthrough; otherwise `usb_stor_dbg()` becomes a dead-code inline macro wrapper and `US_DEBUG(x)` disappears.
- Integration role: lets transport code keep debug callsites without runtime overhead in non-debug builds.
- Dependencies: `struct us_data` and `struct scsi_cmnd` are referenced through declarations included by consumers.
- Risks: non-debug builds still type-check `usb_stor_dbg()` arguments only via the dead inline path; debug-only side effects inside `US_DEBUG(...)` vanish entirely.
- Study notes: this pattern is standard kernel conditional logging, but here it also controls whether `debug.c` is linked at all.
