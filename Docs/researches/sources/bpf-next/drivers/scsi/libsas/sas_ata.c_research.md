# Research: sources/bpf-next/drivers/scsi/libsas/sas_ata.c

Source group: `group-003218-c25f33eab426`
Grouped report: `Docs/researches/groups/group-003218-c25f33eab426_research.md`

## `sources/bpf-next/drivers/scsi/libsas/sas_ata.c`
- Purpose: bridge SATA/STP devices into the SAS domain model and libata error-handling model.
- Important symbols:
  - Error translation/completion: `sas_to_ata_err()`, `sas_ata_task_done()`, `sas_ata_post_internal()`.
  - Command issue path: `sas_ata_qc_issue()` builds a `sas_task` from an `ata_queued_cmd`, converts ATA TF to FIS, sets transfer metadata, and calls LLD `lldd_execute_task`.
  - Reset/readiness helpers: `smp_ata_check_ready_type()`, `smp_ata_check_ready()`, `local_ata_check_ready()`, `sas_ata_wait_after_reset()`, `sas_ata_hard_reset()`.
  - libata ops table: `sas_sata_ops` wires libata callbacks into SAS-specific behavior.
  - Device lifecycle: `sas_ata_init()`, `sas_ata_add_dev()`, `sas_discover_sata()`, `sas_probe_sata()`, suspend/resume helpers.
  - EH hooks: `sas_ata_strategy_handler()`, `sas_ata_eh()`, `sas_ata_schedule_reset()`, `sas_ata_device_link_abort()`.
  - Sysfs attributes: `ncq_prio_supported`, `ncq_prio_enable`, grouped in `sas_ata_sdev_attr_group`.
- Dependencies/integration:
  - Ties together libsas domain devices/expanders, libata port/qc APIs, SCSI EH, and LLD hooks exposed through `struct sas_internal`.
  - Uses SMP helpers from expander code to inspect expander-attached SATA readiness and REPORT PHY SATA data.
- Risks:
  - Completion ownership is tricky: `sas_ata_task_done()`, libsas EH, and libata EH race over who owns/frees `sas_task`.
  - Several error paths intentionally “fake” ATA status/FIS content to drive libata recovery.
  - Link-rate adjustment in `sas_ata_add_dev()` mutates expander PHY settings before discovery; failure there aborts surfacing the device.
- Study notes:
  - Read this as a protocol adaptation layer, not a plain ATA driver.
  - The distinction between SCSI-initiated ATA I/O and internal libata commands matters throughout, especially in abort paths.
