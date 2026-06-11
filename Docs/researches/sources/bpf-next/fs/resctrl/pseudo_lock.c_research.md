# Research: sources/bpf-next/fs/resctrl/pseudo_lock.c

Source group: `group-003656-d8287806d88c`
Grouped report: `Docs/researches/groups/group-003656-d8287806d88c_research.md`

## `sources/bpf-next/fs/resctrl/pseudo_lock.c`
- Purpose: implements cache pseudo-locking on top of CAT, including lifecycle, device exposure, memory allocation/mapping, PM QoS constraints, and measurement hooks.
- Important symbols: `pseudo_lock_init()/free()`, `rdtgroup_locksetup_enter()/exit()`, and `rdtgroup_pseudo_lock_create()/remove()` define the main state machine; `pseudo_lock_region_init()/alloc()` derive region size and allocate backing memory; `pseudo_lock_dev_mmap_prepare()` exposes the locked buffer via char device mmap.
- Dependencies/config: depends on `internal.h`, debugfs, kthreads, PM QoS, and arch-specific pseudo-lock helpers like `resctrl_arch_pseudo_lock_fn` and measurement functions. Real entry points are compiled only with `CONFIG_RESCTRL_FS_PSEUDO_LOCK`.
- Integration role: activated from mode transitions and schemata writes in `rdtgroup.c`/`ctrlmondata.c`. It consumes the parsed CBM/domain info and turns a resctrl group into a persistent pseudo-locked device/debugfs target.
- Risks: many failure paths intentionally leave the group in `PSEUDO_LOCKSETUP`; lock ordering is delicate because device/debugfs creation temporarily drops `rdtgroup_mutex`; mmap requires CPU affinity constraints and direct exposure of `kmalloc` memory; PM QoS cleanup must stay paired.
- Study notes: pseudo-locking is not just a mode bit. It changes permissions, frees the group RMID/CLOSID at different times, creates a device node, and adds debug measurement interfaces.
