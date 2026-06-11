# Research: sources/bpf-next/drivers/scsi/mpt3sas/mpt3sas_trigger_pages.h

Source group: `group-003245-696fc8fcf11b`
Grouped report: `Docs/researches/groups/group-003245-696fc8fcf11b_research.md`

## `sources/bpf-next/drivers/scsi/mpt3sas/mpt3sas_trigger_pages.h`
- Purpose: describes persistent driver trigger configuration pages stored via MPI extended config pages for newer controllers.
- Important symbols: extended page type `MPI2_CONFIG_EXTPAGETYPE_DRIVER_PERSISTENT_TRIGGER`; page versions 0-4; page 0 `TriggerFlags`; pages 1-4 carrying master, MPI-event, SCSI-sense, and IOCStatus/loginfo trigger arrays.
- Dependencies: relies on `mpi/mpi2_cnfg.h` for `MPI2_CONFIG_EXTENDED_PAGE_HEADER` and MPI integer types.
- Integration role: provides the on-controller persistent-storage schema parallel to the in-memory trigger structs from `mpt3sas_trigger_diag.h`.
- Risks: these structs are firmware-facing layout contracts; any field-size or packing drift would break persistence compatibility. Max-entry constants are fixed at 20 for the array pages.
- Study notes: page 0 is the validity bitmap; pages 1-4 carry the actual payloads. That separation is useful when tracing how trigger config is serialized.
