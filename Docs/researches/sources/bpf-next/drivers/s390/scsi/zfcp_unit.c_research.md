# Research: sources/bpf-next/drivers/s390/scsi/zfcp_unit.c

Source group: `group-003165-8ccead43cb97`
Grouped report: `Docs/researches/groups/group-003165-8ccead43cb97_research.md`

## `sources/bpf-next/drivers/s390/scsi/zfcp_unit.c`
- Purpose: track manually configured zfcp LUNs (`zfcp_unit`) and register/remove corresponding SCSI devices.
- Important symbols: `zfcp_unit_scsi_scan()`, `zfcp_unit_queue_scsi_scan()`, `zfcp_unit_find()`, `zfcp_unit_add()`, `zfcp_unit_remove()`, `zfcp_unit_sdev()`, `zfcp_unit_sdev_status()`.
- Dependencies: `zfcp_sysfs_port_units_mutex`, per-port `unit_list_lock`, device model refcounting, FC rport state, and SCSI lookup/scan/remove helpers.
- Integration role: backing implementation for sysfs `unit_add`/`unit_remove` and for post-rport-open rescans initiated from the SCSI/FC side.
- Risks: add/remove correctness depends on lock ordering and device references; `zfcp_unit_add()` intentionally drops the sysfs mutex before calling `zfcp_unit_scsi_scan()` to avoid lock inversion with `zfcp_scsi_sdev_init()`; removal deletes from the unit list before SCSI/device teardown.
- Study notes: FCP LUN conversion is done through `scsilun_to_int((struct scsi_lun *)&unit->fcp_lun)`, so on-disk/in-memory LUN encoding matters to callers.
