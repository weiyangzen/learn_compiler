# Research: sources/bpf-next/drivers/usb/usbip/stub_main.c

Source group: `group-003466-0a7c709ecda3`
Grouped report: `Docs/researches/groups/group-003466-0a7c709ecda3_research.md`

## `sources/bpf-next/drivers/usb/usbip/stub_main.c`
- Purpose: module entry/exit and bus-ID table management for the USB/IP host exporter.
- Important symbols: fixed-size `busid_table[MAX_BUSID]`, `get_busid_priv()`/`put_busid_priv()`, `add_match_busid()`/`del_match_busid()`, driver attrs `match_busid` and `rebind`, `stub_priv_cache`.
- Dependencies: USB device driver registration, slab cache API, shared stub structures.
- Integration role: controls which physical devices are eligible for export via sysfs driver attributes and owns the slab cache used for per-URB `stub_priv`.
- Risks: bus ID table is capacity-limited to 16 entries; locking is two-tiered (`busid_table_lock` plus per-entry lock), so callers must follow the documented ownership rules; rebind path depends on device core attach behavior and parent locking.
- Study notes: module exit deregisters the stub driver, then explicitly rebinds previously exported devices back to normal drivers via `stub_device_rebind()`.
