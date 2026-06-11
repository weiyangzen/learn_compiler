# Research: sources/bpf-next/drivers/md/dm-vdo/vdo.c

Source group: `group-002091-643f69226950`
Grouped report: `Docs/researches/groups/group-002091-643f69226950_research.md`

## `sources/bpf-next/drivers/md/dm-vdo/vdo.c`
- Purpose: core lifecycle and control-plane implementation for a VDO instance: registry membership, thread/workqueue construction, on-disk geometry/superblock load/save, read-only/recovery transitions, synchronous admin actions, and statistics assembly.
- Important symbols/configuration: `device_registry` is a global rwlock-protected list of live `struct vdo`; `initialize_thread_config()` maps logical/physical/hash/bio/admin/journal/packer/dedupe/cpu roles into thread IDs, including the “single thread” mode; `vdo_make()` allocates queues, flusher, packer, data VIO pool, IO submitter, optional bio-ack queue, and CPU queue; `vdo_format()` initializes geometry/component layout for a blank device.
- Read-only handling is a major subsystem here: `read_only_notifier` state machine (`MAY_NOTIFY`, `NOTIFYING`, `MAY_NOT_NOTIFY`, `NOTIFIED`), `vdo_enter_read_only_mode()`, `vdo_wait_until_not_entering_read_only_mode()`, and `vdo_allow_read_only_mode_entry()` coordinate cross-thread transition and deferred notification while suspended.
- Dependencies: heavy coupling to VDO internals in `block-map`, `data-vio`, `dedupe`, `funnel-workqueue`, `io-submitter`, `packer`, `recovery-journal`, `slab-depot`, `statistics`, `vio`, plus Linux block APIs (`bio`, `blkdev_issue_zeroout`, `submit_bio_wait`, `dm_kcopyd`).
- Integration role: this is the top-level object manager for dm-vdo runtime state. Other modules plug into the thread model and lifecycle hooks defined here, and persistence flows through geometry/superblock helpers.
- Risks: many paths assume admin-thread affinity and use `BUG_ON`/assertions for invariants; state publication uses explicit memory barriers (`smp_wmb`/`smp_rmb`); registry uses a plain rwlock list with a TODO to convert to RCU; `vdo_is_read_only()` indexes `threads[vdo_get_callback_thread_id()]`, so callers outside VDO-managed threads would be unsafe.
- Study notes: trace `vdo_make() -> initialize_vdo() -> register_vdo()` first, then the read-only notifier path, then `record_vdo()/vdo_save_components()` for persistence semantics.
