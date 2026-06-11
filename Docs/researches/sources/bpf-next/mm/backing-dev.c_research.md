# Research: sources/bpf-next/mm/backing-dev.c

Source group: `group-003994-ec6b14c4742b`
Grouped report: `Docs/researches/groups/group-003994-ec6b14c4742b_research.md`

## `sources/bpf-next/mm/backing-dev.c`
- Purpose: core backing-device-info (BDI) implementation for writeback accounting, sysfs/debugfs exposure, registration, lifetime management, and optional cgroup writeback splitting.
- Important symbols: global registries `bdi_tree`, `bdi_list`, `bdi_wq`; debugfs stats helpers under `CONFIG_DEBUG_FS`; sysfs device attributes for readahead and dirty-limit ratios/bytes; `wb_init()/wb_shutdown()/wb_exit()` manage `struct bdi_writeback`; `bdi_init()/bdi_alloc()/bdi_register()/bdi_unregister()/bdi_put()` manage BDI lifetime and visibility.
- Configuration/dependencies: `CONFIG_DEBUG_FS` adds debugfs stats; `CONFIG_CGROUP_WRITEBACK` adds per-memcg/blkcg writeback instances, `cgwb_lock`, release workqueue, radix tree lookup/create, and offline cleanup logic; depends on block, cgroup, fs, writeback, device, RCU, and workqueue infrastructure.
- Integration role: infrastructure beneath inode/superblock writeback. It exports `noop_backing_dev_info`, `bdi_alloc`, `bdi_register`, `bdi_put`, `inode_to_bdi`, and related helpers used by other kernel subsystems.
- Risks: concurrency is central. Different locks/RCU domains protect different structures (`bdi_lock`, `cgwb_lock`, `wb->list_lock`, workqueue shutdown ordering). The cgroup writeback path mixes refs, RCU, radix trees, delayed work, and offline cleanup, so lifetime bugs would be subtle.
- Study notes: first separate the non-cgroup BDI lifecycle from the `CONFIG_CGROUP_WRITEBACK` extension. Then trace how a `bdi_writeback` becomes registered, visible, throttled/debuggable, and eventually shut down.
