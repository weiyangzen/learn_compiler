# Research: sources/bpf-next/fs/resctrl/internal.h

Source group: `group-003656-d8287806d88c`
Grouped report: `Docs/researches/groups/group-003656-d8287806d88c_research.md`

## `sources/bpf-next/fs/resctrl/internal.h`
- Purpose: shared internal contract for resctrl FS implementation: core structs, flags, helper inlines, and cross-file function declarations.
- Important symbols: `cpumask_any_housekeeping()` centralizes CPU selection away from `nohz_full`; `struct mon_evt`, `struct mon_data`, `struct rmid_read`, and `struct rdtgroup` are the key runtime objects; `enum rdtgrp_mode` defines sharing/exclusive/pseudo-lock states.
- Dependencies/config: includes kernel resctrl, kernfs, fs-context, and tick APIs. `CONFIG_RESCTRL_FS_PSEUDO_LOCK` gates real pseudo-lock APIs vs inline `-EOPNOTSUPP`/false stubs, so callers can compile unconditionally.
- Integration role: this header is the glue for `rdtgroup.c`, `monitor.c`, `ctrlmondata.c`, and `pseudo_lock.c`; it also exposes global objects like `resctrl_schema_all`, `rdt_all_groups`, `rdtgroup_mutex`, and `mba_mbps_default_event`.
- Risks: behavior changes materially with config macros, especially pseudo-lock and RMID/CLOSID architecture behavior; many functions assume `rdtgroup_mutex` and/or CPU hotplug read lock are already held.
- Study notes: use this file as the index for subsystem ownership. The function prototypes also show which responsibilities are arch-specific versus FS-core.
