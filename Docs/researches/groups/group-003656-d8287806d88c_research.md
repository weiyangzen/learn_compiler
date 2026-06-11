## `sources/bpf-next/fs/resctrl/ctrlmondata.c`
- Purpose: implements most resctrl file I/O for control/monitor data paths: `schemata` parsing/showing, MBps event selection, monitor reads, and `io_alloc` enable/CBM management.
- Important symbols: `bw_validate()` and `cbm_validate()` enforce MBA/CAT input constraints; `parse_bw()`, `parse_cbm()`, and `parse_line()` build per-domain staged configs; `rdtgroup_schemata_write()` commits staged values through `resctrl_arch_update_domains()`; `rdtgroup_mondata_show()` formats monitor reads including fixed-point values via `print_event_value()`.
- Dependencies/config: tightly coupled to `internal.h` types (`rdtgroup`, `mon_evt`, `rmid_read`, `resctrl_schema`) and many arch hooks such as `resctrl_arch_get_config()`, `resctrl_arch_update_domains()`, `resctrl_arch_mon_ctx_alloc()`, `resctrl_arch_io_alloc_enable()`. Pseudo-lock behavior is compiled through helpers declared in `internal.h`.
- Integration role: this is the user-facing parser/formatter layer between kernfs files and hardware/resource-domain state. It stages writes, applies arch updates, and translates per-domain monitor reads into file contents.
- Risks: many operations depend on global locking plus `cpus_read_lock()`/CPU-hotplug assumptions; error handling is stringly via `rdt_last_cmd_*`; pseudo-lock and overlap rules are subtle; `io_alloc` reserves the highest CLOSID and must stay synchronized with CDP peer configs.
- Study notes: follow the write path in order: file write -> `rdtgroup_schemata_write()` -> `rdtgroup_parse_resource()` -> parser -> staged configs -> `resctrl_arch_update_domains()`. For monitoring, read `mon_event_read()` together with `monitor.c`’s `mon_event_count()`.

## `sources/bpf-next/fs/resctrl/internal.h`
- Purpose: shared internal contract for resctrl FS implementation: core structs, flags, helper inlines, and cross-file function declarations.
- Important symbols: `cpumask_any_housekeeping()` centralizes CPU selection away from `nohz_full`; `struct mon_evt`, `struct mon_data`, `struct rmid_read`, and `struct rdtgroup` are the key runtime objects; `enum rdtgrp_mode` defines sharing/exclusive/pseudo-lock states.
- Dependencies/config: includes kernel resctrl, kernfs, fs-context, and tick APIs. `CONFIG_RESCTRL_FS_PSEUDO_LOCK` gates real pseudo-lock APIs vs inline `-EOPNOTSUPP`/false stubs, so callers can compile unconditionally.
- Integration role: this header is the glue for `rdtgroup.c`, `monitor.c`, `ctrlmondata.c`, and `pseudo_lock.c`; it also exposes global objects like `resctrl_schema_all`, `rdt_all_groups`, `rdtgroup_mutex`, and `mba_mbps_default_event`.
- Risks: behavior changes materially with config macros, especially pseudo-lock and RMID/CLOSID architecture behavior; many functions assume `rdtgroup_mutex` and/or CPU hotplug read lock are already held.
- Study notes: use this file as the index for subsystem ownership. The function prototypes also show which responsibilities are arch-specific versus FS-core.

## `sources/bpf-next/fs/resctrl/monitor.c`
- Purpose: manages monitoring state and RMID lifecycle, including limbo/free tracking, MBM counter assignment, overflow polling, and monitor-event registration/configuration.
- Important symbols: `struct rmid_entry` plus `rmid_free_lru`, `rmid_ptrs`, and `closid_num_dirty_rmid` implement reusable RMID accounting; `alloc_rmid()`/`free_rmid()` drive group monitor-ID allocation; `mon_event_count()` and its helpers perform event reads; `mbm_handle_overflow()` updates MBM state and MBA software control feedback.
- Dependencies/config: relies on arch RMID encoding/decoding and reads (`resctrl_arch_rmid_idx_*`, `resctrl_arch_rmid_read`, `resctrl_arch_cntr_read`, `resctrl_arch_config_cntr`, etc.). `CONFIG_RESCTRL_RMID_DEPENDS_ON_CLOSID` changes allocation strategy significantly.
- Integration role: this is the runtime monitoring engine behind files created by `rdtgroup.c` and read through `ctrlmondata.c`. It also initializes event visibility and BMEC/assignment-related features for L3 monitor resources.
- Risks: RMID reuse is correctness-sensitive; limbo cleanup depends on periodic occupancy reads and force-free fallback during offline; partial counter assignment is explicitly possible; overflow work iterates all groups under the global mutex and may become expensive.
- Study notes: separate the subsystem into three concerns: RMID allocator, event read path, and MBM-assignable-counter management. `mon_event_all[]` is the authoritative event table.

## `sources/bpf-next/fs/resctrl/monitor_trace.h`
- Purpose: defines the `trace_resctrl:mon_llc_occupancy_limbo` tracepoint used when checking whether RMIDs can leave limbo.
- Important symbols: single `TRACE_EVENT(mon_llc_occupancy_limbo, ...)` records `ctrl_hw_id`, `mon_hw_id`, `domain_id`, and `llc_occupancy_bytes`.
- Dependencies/config: standard tracepoint machinery via `<linux/tracepoint.h>` and `define_trace.h`; included from `monitor.c` with `CREATE_TRACE_POINTS`.
- Integration role: observability hook for limbo cleanup decisions in `__check_limbo()`, useful for diagnosing RMID recycling and occupancy threshold behavior.
- Risks: no functional risk in this header itself, but trace field naming reflects the CLOSID/RMID distinction and may be important on architectures where RMID depends on CLOSID.
- Study notes: the tracepoint documents the intended public/debug vocabulary better than comments alone: “ctrl_hw_id” for CLOSID-like value and “mon_hw_id” for RMID-like value.

## `sources/bpf-next/fs/resctrl/pseudo_lock.c`
- Purpose: implements cache pseudo-locking on top of CAT, including lifecycle, device exposure, memory allocation/mapping, PM QoS constraints, and measurement hooks.
- Important symbols: `pseudo_lock_init()/free()`, `rdtgroup_locksetup_enter()/exit()`, and `rdtgroup_pseudo_lock_create()/remove()` define the main state machine; `pseudo_lock_region_init()/alloc()` derive region size and allocate backing memory; `pseudo_lock_dev_mmap_prepare()` exposes the locked buffer via char device mmap.
- Dependencies/config: depends on `internal.h`, debugfs, kthreads, PM QoS, and arch-specific pseudo-lock helpers like `resctrl_arch_pseudo_lock_fn` and measurement functions. Real entry points are compiled only with `CONFIG_RESCTRL_FS_PSEUDO_LOCK`.
- Integration role: activated from mode transitions and schemata writes in `rdtgroup.c`/`ctrlmondata.c`. It consumes the parsed CBM/domain info and turns a resctrl group into a persistent pseudo-locked device/debugfs target.
- Risks: many failure paths intentionally leave the group in `PSEUDO_LOCKSETUP`; lock ordering is delicate because device/debugfs creation temporarily drops `rdtgroup_mutex`; mmap requires CPU affinity constraints and direct exposure of `kmalloc` memory; PM QoS cleanup must stay paired.
- Study notes: pseudo-locking is not just a mode bit. It changes permissions, frees the group RMID/CLOSID at different times, creates a device node, and adds debug measurement interfaces.

## `sources/bpf-next/fs/resctrl/rdtgroup.c`
- Purpose: core resctrl filesystem implementation: mount/unmount, group creation/removal/rename, file registration, CPU/task assignment, default allocation setup, monitor-directory creation, and domain online/offline handling.
- Important symbols: global state (`rdtgroup_mutex`, `rdt_all_groups`, `resctrl_schema_all`, `resctrl_mounted`); CLOSID allocator (`closid_init/alloc/free`); kernfs bridge (`rdtgroup_kn_lock_live()`, `rdtgroup_add_files()`, `rdtgroup_mkdir/rmdir/rename()`); task/CPU migration (`rdtgroup_tasks_write()`, `rdtgroup_cpus_write()`, `update_closid_rmid()`); mount path (`rdt_get_tree()`) and teardown (`rdt_kill_sb()`, `resctrl_exit()`).
- Dependencies/config: extensive use of kernfs, fs_context, resctrl arch hooks, monitor helpers from `monitor.c`, and pseudo-lock hooks. Feature visibility is driven by `rftype.fflags`, runtime arch capability checks, and mount options (`cdp`, `cdpl2`, `mba_MBps`, `debug`).
- Integration role: orchestrator of the whole subsystem. Other files mostly implement operations that this file wires into kernfs and lifecycle events.
- Risks: high concurrency complexity around kernfs active refs, CPU hotplug, and global mutexing; teardown must coordinate task moves, CLOSID/RMID recycling, and delayed work; file visibility is mutable at runtime; group rename for MON groups changes parent CLOSID relationships.
- Study notes: start here for system structure. Follow `res_common_files[]` to map userspace files to handlers, then `rdt_get_tree()` for mount setup, then `rdtgroup_mkdir_*()` and `rdtgroup_rmdir_*()` for lifecycle.

## `sources/bpf-next/fs/romfs/Kconfig`
- Purpose: build-time configuration for the RomFS filesystem and its supported backing stores.
- Important symbols/configuration: `ROMFS_FS` is the main tristate; a `choice` selects block-backed, MTD-backed, or both; derived bools `ROMFS_ON_BLOCK` and `ROMFS_ON_MTD` enable code paths and `ROMFS_ON_BLOCK` selects `BUFFER_HEAD`.
- Dependencies: top-level dependency is `BLOCK || MTD`; MTD support has module/built-in compatibility constraints (`MTD=y || (ROMFS_FS=m && MTD)`).
- Integration role: drives conditional compilation seen in `Makefile`, `internal.h`, `mmap-nommu.c`, and `storage.c`.
- Risks: configuration matrix matters. A bad combination would remove all backing-store implementations, hence the compile-time guard in `storage.c`.
- Study notes: `ROMFS_BACKED_BY_BOTH` is just UI; actual source selection uses the derived `ROMFS_ON_*` symbols.

## `sources/bpf-next/fs/romfs/Makefile`
- Purpose: defines the RomFS object list and conditional NOMMU/MMTD build composition.
- Important symbols/configuration: `obj-$(CONFIG_ROMFS_FS) += romfs.o`; core objects are `storage.o` and `super.o`; `mmap-nommu.o` is added only when `CONFIG_MMU != y` and `CONFIG_ROMFS_ON_MTD` is enabled.
- Dependencies: directly mirrors the Kconfig-derived symbols, especially the backing-store choice and MMU state.
- Integration role: minimal build glue that determines whether direct MTD NOMMU mmap support is linked into the filesystem module/object.
- Risks: none in logic beyond ensuring Kconfig and source `#ifdef`s stay aligned.
- Study notes: useful for understanding why `romfs_ro_fops` is conditionally defined in `internal.h`.

## `sources/bpf-next/fs/romfs/internal.h`
- Purpose: private RomFS declarations shared across implementation files.
- Important symbols: `struct romfs_inode_info` extends `inode` with metadata/data offsets; `romfs_maxsize()` treats `sb->s_fs_info` as the maximum filesystem size; `ROMFS_I()` is the typed accessor; `romfs_ro_fops` is switched to NOMMU-specific ops when applicable.
- Dependencies/config: depends on `<linux/romfs_fs.h>` and compile-time config around `CONFIG_MMU` and `CONFIG_ROMFS_ON_MTD`.
- Integration role: ties storage code, inode layout, and optional NOMMU file operations together.
- Risks: `romfs_maxsize()` assumes `s_fs_info` is already populated with a size-like value; consumers must respect that convention.
- Study notes: small but important header; the meaning of `i_metasize` and `i_dataoffset` explains how `mmap-nommu.c` computes physical mapping offsets.

## `sources/bpf-next/fs/romfs/mmap-nommu.c`
- Purpose: provides read-only NOMMU mmap support for RomFS when backed by MTD.
- Important symbols: `romfs_get_unmapped_area()` validates mapping bounds and forwards to `mtd_get_unmapped_area()` using inode `i_dataoffset`; `romfs_mmap_prepare()` only permits shared mappings; `romfs_mmap_capabilities()` exposes MTD mmap capabilities; `romfs_ro_fops` installs these hooks.
- Dependencies/config: only relevant for `!CONFIG_MMU && CONFIG_ROMFS_ON_MTD`; depends on `mtd/super.h` and inode metadata from `ROMFS_I()`.
- Integration role: replaces generic read-only file ops so NOMMU systems can map RomFS file data directly from addressable MTD storage.
- Risks: bounds validation is careful but easy to get wrong; only shared mappings are allowed; absence of `s_mtd` degrades to `-ENOSYS`/copy mappings.
- Study notes: mapping offset is file-page offset plus filesystem data offset, not inode metadata offset. This file is narrowly scoped and build-gated.

## `sources/bpf-next/fs/romfs/storage.c`
- Purpose: backend-neutral storage helpers for RomFS reads and string operations, with separate MTD and block-device implementations.
- Important symbols: MTD helpers `romfs_mtd_read/strnlen/strcmp`; block helpers `romfs_blk_read/strnlen/strcmp`; public dispatchers `romfs_dev_read()`, `romfs_dev_strnlen()`, and `romfs_dev_strcmp()` enforce filesystem bounds before choosing `s_mtd` or `s_bdev`.
- Dependencies/config: compile-time split across `CONFIG_ROMFS_ON_MTD` and `CONFIG_ROMFS_ON_BLOCK`; block path uses `sb_bread()`/`buffer_head`; MTD path uses `mtd_read()`. There is a hard `#error` if neither backing store is compiled.
- Integration role: low-level I/O shim used by higher-level RomFS parsing code (`super.o` not shown) to access image bytes safely and uniformly.
- Risks: pointer arithmetic on `void *buf` in `romfs_blk_read()` relies on kernel/GNU C behavior; string compare logic assumes trailing NUL semantics from on-disk format; short reads are converted to `-EIO`.
- Study notes: the public helpers are the main API surface. They centralize size-limit checks via `romfs_maxsize()` before dispatching to the backing-store-specific implementation.
