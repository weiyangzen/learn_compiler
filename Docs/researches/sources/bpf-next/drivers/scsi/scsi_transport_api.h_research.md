# Research: sources/bpf-next/drivers/scsi/scsi_transport_api.h

Source group: `group-003274-f4e9714274af`
Grouped report: `Docs/researches/groups/group-003274-f4e9714274af_research.md`

## `sources/bpf-next/drivers/scsi/scsi_transport_api.h`
- Purpose: tiny internal header declaring the transport-facing error-handler trigger.
- Important symbols: `scsi_schedule_eh(struct Scsi_Host *shost)`.
- Dependencies: relies on `struct Scsi_Host` being visible from including context; no includes are present here.
- Integration role: provides a minimal API surface for transport code to request SCSI error handling without pulling in broader private headers.
- Risks/study notes: the header is intentionally thin; semantics and implementation are entirely elsewhere, so this file is mainly a dependency-management boundary.
