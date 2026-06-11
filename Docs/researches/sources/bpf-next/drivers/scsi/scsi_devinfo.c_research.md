# Research: sources/bpf-next/drivers/scsi/scsi_devinfo.c

Source group: `group-003273-1344a58edbe2`
Grouped report: `Docs/researches/groups/group-003273-1344a58edbe2_research.md`

## `sources/bpf-next/drivers/scsi/scsi_devinfo.c`
- Purpose: maintains static and dynamic per-device quirk / blacklist / whitelist flag tables, keyed by vendor+model, for scan-time behavior overrides.
- Important symbols: `struct scsi_dev_info_list` and `struct scsi_dev_info_list_table`; very large `scsi_static_device_list[]`; add/find helpers `scsi_dev_info_list_add_keyed()`, `scsi_dev_info_list_find()`, `scsi_get_device_flags_keyed()`; module params `dev_flags` and `default_dev_flags`.
- Configuration and dependencies: `/proc/scsi/device_info` read/write support is gated by `CONFIG_SCSI_PROC_FS`; uses `enum scsi_devinfo_key` keyed tables and visible quirk bits like `BLIST_*`.
- Integration role: `scsi_get_device_flags_keyed()` is the lookup API used during device discovery; `scsi_init_devinfo()` seeds the global list from module parameters and the built-in compatibility table.
- Risks: no locking is visible around list mutation/lookup, so callers rely on external serialization; matching semantics differ between “compatible” entries and exact padded entries; dynamic entries are inserted at the head while compatible/static ones go to the tail, so precedence depends on insertion order.
- Study notes: the parser `scsi_dev_info_list_add_str()` expects `vendor:model:flag[,v:m:f]` and mutates the input buffer with `strsep()`. The “compatible” path trims and prefix-matches model strings, which is easy to miss when debugging why a quirk fired.
