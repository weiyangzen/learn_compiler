# Research: sources/bpf-next/include/scsi/scsi_cmnd.h

Source group: `group-003845-a192675cbf94`
Grouped report: `Docs/researches/groups/group-003845-a192675cbf94_research.md`

## `sources/bpf-next/include/scsi/scsi_cmnd.h`
Purpose: core definition of `struct scsi_cmnd` and helpers for request mapping, scatter-gather access, residuals, protection information, and result byte manipulation. Important symbols include `MAX_COMMAND_SIZE`, `struct scsi_data_buffer`, `struct scsi_pointer`, command flags/state, `enum scsi_cmnd_submitter`, `scsi_cmd_to_rq()`, `scsi_cmd_priv()`, SG helpers, LBA/sector helpers, PI/DIF enums and accessors, and host/status byte setters/getters. Dependencies include DMA/block-layer APIs, T10 PI, scatterlists, timers, and `scsi_device.h`. Integration role: this is the central command object every SCSI LLDD and transport manipulates. Risks/study notes: comments split immutable-above vs LLD-modifiable-below fields inside `struct scsi_cmnd`; command CDB storage is 32 bytes even though `MAX_COMMAND_SIZE` is 16 because varlen and extended commands exist; PI transfer length calculation depends on `prot_flags` and device sector size.
