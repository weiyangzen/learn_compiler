# Research: sources/bpf-next/include/scsi/scsi_tcq.h

Source group: `group-003845-a192675cbf94`
Grouped report: `Docs/researches/groups/group-003845-a192675cbf94_research.md`

## `sources/bpf-next/include/scsi/scsi_tcq.h`
Purpose: tagged-command-queue helper for mapping blk-mq tags back to active `scsi_cmnd`s. Important symbol is `scsi_host_find_tag()` plus `SCSI_NO_TAG`. Dependencies are block layer, `scsi_cmnd`, `scsi_device`, and `scsi_host`. Integration role: LLDD/EH code can recover an in-flight command from a unique tag, especially in multi-hardware-queue mode. Risks/study notes: the helper only exists under `CONFIG_BLOCK`; it assumes blk-mq unique tags for multi-queue hosts and validates queue bounds plus `blk_mq_request_started()` before returning a command.
