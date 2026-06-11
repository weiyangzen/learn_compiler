# Research: sources/bpf-next/include/scsi/scsi_eh.h

Source group: `group-003845-a192675cbf94`
Grouped report: `Docs/researches/groups/group-003845-a192675cbf94_research.md`

## `sources/bpf-next/include/scsi/scsi_eh.h`
Purpose: SCSI error-handling support declarations and saved-command state container. Important symbols are EH finish/flush/report helpers, `scsi_check_sense()`, deferred-sense test, sense-info extraction, ioctl reset, and `struct scsi_eh_save` with command/request fields preserved across EH command rewriting. Dependencies are scatterlists, `scsi_cmnd.h`, and common sense parsing. Integration role: used by the midlayer and transports/LLDDs during timeout recovery, bus/device reset reporting, and synthetic REQUEST SENSE or TMF flows. Risks/study notes: `scsi_eh_save` must mirror enough mutable command/request state to restore safely; inline deferred-sense logic depends on response-code semantics only.
