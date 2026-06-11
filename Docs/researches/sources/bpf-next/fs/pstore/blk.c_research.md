# Research: sources/bpf-next/fs/pstore/blk.c

Source group: `group-003654-7c32b4f5f79d`
Grouped report: `Docs/researches/groups/group-003654-7c32b4f5f79d_research.md`

## `sources/bpf-next/fs/pstore/blk.c`
- Purpose: provides a pstore backend for block storage, either through a dedicated `pstore_device_info` provider or a best-effort generic block-file path.
- Important symbols: module params `kmsg_size`, `max_reason`, `pmsg_size`, `console_size`, `ftrace_size`, `best_effort`, `blkdev`; registration API `register_pstore_device()` / `unregister_pstore_device()`; generic I/O helpers `psblk_generic_blk_read/write()`; init path `__best_effort_init()`.
- Dependencies/config: uses `pstore_zone` as the actual backend interface, block-layer file access (`filp_open`, `kernel_read/write`, `bdev_nr_bytes`), and early boot helpers when built-in.
- Integration role: translates module/Kconfig sizing into a `pstore_zone_info` registration and optionally synthesizes a backend from a normal block device when no panic-aware driver exists.
- Risks: best-effort mode explicitly lacks dedicated `panic_write`; writes refuse interrupt/IRQ-disabled contexts; visible macros are suspicious, especially `verify_size()` assigning through `dev->zone.name`, which looks inconsistent with later `dev->zone.name = KBUILD_MODNAME`.
- Study notes: the exported ABI here is mostly module parameters and `register_pstore_device()` for non-block providers; compare with `zone.c` to see where storage layout is actually managed.
