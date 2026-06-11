# Research: sources/bpf-next/drivers/scsi/qla2xxx/qla_bsg.c

Source group: `group-003257-59a9d7d6a3ff`
Grouped report: `Docs/researches/groups/group-003257-59a9d7d6a3ff_research.md`

## `sources/bpf-next/drivers/scsi/qla2xxx/qla_bsg.c`
Purpose: BSG request handling for qla2xxx, covering ELS/CT passthrough, vendor diagnostics, flash operations, management commands, and timeout/abort cleanup.

Important symbols/configuration: `qla24xx_bsg_request` dispatches by FC BSG message code; `qla2x00_process_els` and `qla2x00_process_ct` build passthrough SRBs; `qla2x00_process_vendor_specific` fans out many vendor opcodes such as loopback, A84 reset/update/mgmt, IIDMA, flash read/write, FRU/I2C, bidirectional IOCBs, serdes ops, BBCR, D-port diagnostics, private stats, host stats/port management, mailbox passthrough, and image validation; `qla2x00_bsg_job_done` and `qla2x00_bsg_sp_free` are the SRB completion/free path; `qla24xx_bsg_timeout` searches outstanding queues and aborts timed-out BSG SRBs.

Dependencies/integration: depends on `qla_def.h`, `qla_gbl.h`, `qla_bsg.h` ABI constants, BSG core, DMA mapping/coherent memory, workqueues, completions, and generation-specific helper routines. It bridges userspace management tools to mailbox/IOCB firmware interfaces.

Risks/study notes: this is a high-risk boundary because it mixes user-controlled payloads, DMA mapping, firmware commands, and many hardware-specific branches; completion semantics are inconsistent by design in places, with some helpers always returning `0` and encoding status in `vendor_rsp`, while others return errno directly; timeout recovery walks outstanding SRBs under qpair locks and may force `bsg_job_done` if firmware abort does not finish, making lifetime/refcount correctness central.
