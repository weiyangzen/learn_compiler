# Research: sources/bpf-next/include/scsi/scsi_transport.h

Source group: `group-003845-a192675cbf94`
Grouped report: `Docs/researches/groups/group-003845-a192675cbf94_research.md`

## `sources/bpf-next/include/scsi/scsi_transport.h`
Purpose: generic SCSI transport class extension framework. Important symbols are `struct scsi_transport_template`, transport-specific private-size/offset reservation helpers, per-object transport data accessors, and `scsi_init_limits()`. Dependencies are transport_class, block layer, host/device core, and alignment helpers. Integration role: FC/SAS/SPI/SRP/iSCSI transport classes build on this to extend `scsi_device`, `scsi_target`, and `Scsi_Host` with transport-managed storage and optional scan/EH behavior. Risks/study notes: reservation helpers `BUG_ON` if called twice, so layout initialization is one-shot; offsets are pointer-aligned and directly affect memory layout of every host/device/target instance.
