# Research: sources/bpf-next/drivers/scsi/aic7xxx/scsi_iu.h

Source group: `group-003175-02b13478de3e`
Grouped report: `Docs/researches/groups/group-003175-02b13478de3e_research.md`

## `sources/bpf-next/drivers/scsi/aic7xxx/scsi_iu.h`
- Purpose: definitions for SCSI status information units and task-management IU constants.
- Important symbols/config: `struct scsi_status_iu_header`, `SIU_SNSVALID`, `SIU_RSPVALID`, `SIU_PKTFAIL_*`, `SIU_SENSE_OFFSET()`, `SIU_TASKMGMT_*`.
- Dependencies/integration: relies on `scsi_4btoul()` from `aiclib.h` for length/code decoding; relevant to packetized/IU-capable transports.
- Risks/study notes: layout is wire-format oriented with variable-length trailing fields; consumers must compute offsets carefully from flags and embedded big-endian lengths.
