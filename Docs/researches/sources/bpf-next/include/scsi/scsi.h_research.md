# Research: sources/bpf-next/include/scsi/scsi.h

Source group: `group-003845-a192675cbf94`
Grouped report: `Docs/researches/groups/group-003845-a192675cbf94_research.md`

## `sources/bpf-next/include/scsi/scsi.h`
Purpose: public midlayer-facing SCSI constants, timeout defaults, mode-select header layout, status helpers, and ioctl identifiers. Important symbols include `SCSI_DEFAULT_EH_TIMEOUT`, well-known LUN constants and `scsi_is_wlun()`, `enum scsi_disposition`, `enum scsi_qc_status`, default command timeouts, and inline status classification helpers `scsi_status_is_check_condition()` / `scsi_status_is_good()`. Dependencies are common/proto/status SCSI headers and `HZ`. Integration role: foundational shared header used by host, device, transport, and SG interfaces. Risks/study notes: status helpers intentionally mask reserved status bit 0; host byte handling (`DID_NO_CONNECT`) is folded into “good” vs failure classification; ioctl values here are ABI-visible to userspace.
