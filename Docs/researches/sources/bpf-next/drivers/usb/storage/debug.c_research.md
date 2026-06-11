# Research: sources/bpf-next/drivers/usb/storage/debug.c

Source group: `group-003458-1917c346f7ea`
Grouped report: `Docs/researches/groups/group-003458-1917c346f7ea_research.md`

## `sources/bpf-next/drivers/usb/storage/debug.c`
- Purpose: debug/logging implementation for the USB storage core.
- Important symbols: `usb_stor_show_command()` maps many SCSI opcodes to human-readable names and dumps up to 16 command bytes; `usb_stor_show_sense()` formats sense key plus ASC/ASCQ using SCSI helper tables; `usb_stor_dbg()` emits `dev_vprintk_emit(LOGLEVEL_DEBUG, ...)` against the USB device.
- Dependencies: `struct us_data`, SCSI debug/string helpers, and `debug.h` declarations/macros.
- Integration role: exported `usb_stor_dbg()` is used by both core and vendor `ums-*` modules; other helpers are only compiled when `CONFIG_USB_STORAGE_DEBUG` is enabled.
- Risks: command-name table is partial and defaults to “unknown command”; debug output volume can be high for verbose transports.
- Study notes: this file is only built when `USB_STORAGE_DEBUG` is enabled in the Makefile.
