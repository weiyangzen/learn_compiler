# Research: sources/bpf-next/include/linux/nubus.h

Source group: `group-003793-afbbbfa5b306`
Grouped report: `Docs/researches/groups/group-003793-afbbbfa5b306_research.md`

## `sources/bpf-next/include/linux/nubus.h`
- Purpose: public driver-facing API for classic NuBus devices/resources, including ROM directory parsing, driver registration, and procfs exposure.
- Important symbols/config: `struct nubus_dir`, `nubus_dirent`, `nubus_board`, `nubus_rsrc`, `nubus_driver`; iteration macros over functional resources; directory parsing helpers; procfs helpers under `CONFIG_PROC_FS`; driver-model helpers and `nubus_slot_addr()`.
- Dependencies/integration: depends on generic device model plus architecture/uapi NuBus definitions; acts like a bus subsystem contract for discovery and per-board resources.
- Risks/study notes: APIs return `0`/`-1` rather than errno style for many directory routines; ROM resource parsing is low-level and pointer-heavy; slot 0 is special and several fields are documented as bogus/useless there.
