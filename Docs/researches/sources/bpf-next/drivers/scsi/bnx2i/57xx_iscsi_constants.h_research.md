# Research: sources/bpf-next/drivers/scsi/bnx2i/57xx_iscsi_constants.h

Source group: `group-003190-b35870a775de`
Grouped report: `Docs/researches/groups/group-003190-b35870a775de_research.md`

## `sources/bpf-next/drivers/scsi/bnx2i/57xx_iscsi_constants.h`
Purpose: hardware/software interface constants for NetXtreme II iSCSI offload firmware.

Important symbols/configuration: opcodes (`ISCSI_KWQE_OPCODE_*`, `ISCSI_KCQE_OPCODE_*`, cleanup opcodes), task types (`ISCSI_TASK_TYPE_*`), completion status/error codes (`ISCSI_KCQE_COMPLETION_STATUS_*`), queue doorbell sizes (`ISCSI_*_DB_SIZE`), page-size codes, protocol sizes, and `B577XX_ISCSI_CONNECTION_TYPE`.

Dependencies: consumed by `57xx_iscsi_hsi.h` structure layouts and the driver implementation in `bnx2i_hwi.c`/other transport code.

Integration role: defines the numeric ABI shared with firmware/CNIC. These values drive KWQE/KCQE formatting, error classification, and queue-page-table offsets, especially for 57710-class devices.

Risks: these constants are ABI, so numeric drift breaks firmware interaction. Error/status values are reused in recovery logic; misclassification can change whether the driver logs warnings vs tears down sessions.

Study notes: keep this file open while reading `bnx2i_hwi.c`; many switch statements are keyed directly by these values.
