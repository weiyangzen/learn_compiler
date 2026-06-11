# Research: sources/bpf-next/include/scsi/scsi_proto.h

Source group: `group-003845-a192675cbf94`
Grouped report: `Docs/researches/groups/group-003845-a192675cbf94_research.md`

## `sources/bpf-next/include/scsi/scsi_proto.h`
Purpose: canonical SCSI opcode, status, sense-key, device-type, protocol, and selected protocol-structure definitions shared by initiator and target code. Important symbols are the long opcode table, `struct scsi_varlen_cdb_hdr`, SAM status enum, sense keys, device type constants, `enum scsi_protocol`, `struct scsi_lun`, and newer SBC/ZBC/streaming descriptors. Dependencies are generic types and build assertions. Integration role: foundational protocol vocabulary for the entire SCSI stack and userspace-facing ABIs that include these values. Risks/study notes: many constants are externally standardized and effectively ABI-locked; bitfield definitions in stream / IO advice descriptors are endian-sensitive; `SCSI_MAX_VARLEN_CDB_SIZE` and service-action constants matter for command parsers.
