# Research: sources/bpf-next/drivers/scsi/aacraid/linit.c

Source group: `group-003171-4af219f359d2`
Grouped report: `Docs/researches/groups/group-003171-4af219f359d2_research.md`

## `sources/bpf-next/drivers/scsi/aacraid/linit.c`
- Purpose: top-level Linux driver entry for `aacraid`; defines PCI matching, per-board identity/quirks, SCSI host template, sysfs/chardev interfaces, probe/remove/shutdown, PM, PCI error recovery, and SCSI error-handling callbacks.
- Important symbols: `aac_pci_tbl`, `aac_drivers`, `aac_driver_template`, `aac_probe_one()`, `aac_remove_one()`, `__aac_shutdown()`, `aac_acquire_resources()/aac_release_resources()`, `aac_sdev_configure()`, `aac_change_queue_depth()`, `aac_eh_abort()/dev_reset()/target_reset()/bus_reset()/host_reset()`.
- Dependencies: all hardware init entry points (`aac_rx_init`, `aac_rkt_init`, `aac_sa_init`, `aac_nark_init`, `aac_src_init`, `aac_srcv_init`), SCSI midlayer APIs, PCI PM/ERS hooks, and the shared adapter metadata populated by other files.
- Integration role: binds PCI devices to a `Scsi_Host` and `struct aac_dev`, chooses the hardware backend via `driver_data` indexing into `aac_drivers`, exposes management interfaces, and coordinates teardown/recovery across normal remove, suspend/resume, and PCI error paths.
- Risks and study notes: PCI ID table order is explicitly significant; resource teardown is repeated across several paths and must stay consistent; queue-depth logic mixes firmware-reported device classes with host-wide heuristics; EH paths linearly scan `aac->fibs` and key off `callback_data`/flags, so ownership conventions matter; sysfs reset funnels into `aac_reset_adapter()`, making reset semantics visible to userspace.
