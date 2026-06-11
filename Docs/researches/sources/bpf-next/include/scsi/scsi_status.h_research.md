# Research: sources/bpf-next/include/scsi/scsi_status.h

Source group: `group-003845-a192675cbf94`
Grouped report: `Docs/researches/groups/group-003845-a192675cbf94_research.md`

## `sources/bpf-next/include/scsi/scsi_status.h`
Purpose: definitions for SCSI message byte values and host status byte values. Important symbols are `enum scsi_msg_byte` and `enum scsi_host_status`, including transport-specific newer host byte codes like `DID_TRANSPORT_DISRUPTED`, `DID_TRANSPORT_FAILFAST`, and `DID_TRANSPORT_MARGINAL`. Dependencies are minimal: types plus `scsi_proto.h`. Integration role: status/result composition used by LLDDs, transports, SG, and midlayer helpers. Risks/study notes: comments preserve compatibility gaps in host-byte numbering; old aliases such as `BUS_DEVICE_RESET` remain for compatibility and can obscure newer naming.
