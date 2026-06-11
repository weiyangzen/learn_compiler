# Research: sources/bpf-next/drivers/scsi/esas2r/esas2r_main.c

Source group: `group-003200-4b097870b141`
Grouped report: `Docs/researches/groups/group-003200-4b097870b141_research.md`

## `sources/bpf-next/drivers/scsi/esas2r/esas2r_main.c`
- Purpose: main PCI/SCSI integration unit for `esas2r`: module metadata, parameter validation, PCI probe/remove, `Scsi_Host` registration, sysfs/proc exposure, request lifecycle helpers, reset/error handling, firmware-event dispatch, and several utility conversions.
- Important symbols/configuration: global adapter registry `esas2r_adapters[]` and `found_adapters`; many module params (`sgl_page_size`, `num_sg_lists`, `sg_tablesize`, `num_requests`, `num_ae_requests`, `cmd_per_lun`, `can_queue`, `esas2r_max_sectors`, `interrupt_mode`); `driver_template`; PCI table and `esas2r_pci_driver`; sysfs `bin_attr_*`; queue path `esas2r_queuecommand`; EH hooks `esas2r_eh_abort`, `esas2r_*_reset`; request pool helpers `esas2r_alloc_request`/`esas2r_free_request`.
- Dependencies: PCI core, SCSI midlayer, sysfs/procfs, timers/tasklets/workqueues, DMA-mapped SG handling, and many adapter/firmware primitives defined elsewhere in the driver.
- Integration role: this is the glue that turns firmware request machinery into a Linux SCSI HBA: it allocates host+adapter memory, registers callbacks, exports sysfs and proc control channels, reacts to firmware target-state changes by adding/removing `scsi_device`s, and converts firmware request statuses into Linux completion/error semantics.
- Risks: `esas2r_info()` uses a static 512-byte buffer, so concurrent readers share it; proc-node registration is lazy/global (`esas2r_proc_host`, `esas2r_proc_major`) rather than per-adapter; several waits poll with sleeps; sysfs write wrapper `write_fs()` returns a truncated header-sized length rather than the lower-layer result, which is unusual ABI behavior.
- Study notes: useful reading order is probe/init, queuecommand/completion, error handlers, then firmware-event work. The target hotplug path is spread across this file and `esas2r_targdb.c`.
