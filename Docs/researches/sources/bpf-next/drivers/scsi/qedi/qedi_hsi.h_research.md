# Research: sources/bpf-next/drivers/scsi/qedi/qedi_hsi.h

Source group: `group-003255-df3d8acbd7a8`
Grouped report: `Docs/researches/groups/group-003255-df3d8acbd7a8_research.md`

## `sources/bpf-next/drivers/scsi/qedi/qedi_hsi.h`
Purpose: minimal driver-local wrapper around QED hardware/software interface headers, plus a local iSCSI command queue element definition.

Important symbols/configuration:
- Includes `common_hsi.h`, `storage_common.h`, `tcp_common.h`, `iscsi_common.h`.
- Defines `struct iscsi_cmdqe`.
- Defines `enum iscsi_cmd_hdr_type` for BHS/AHS layout classification.

Dependencies:
- Entirely HSI-oriented; bridges generic QED protocol headers into QEDI-specific firmware formatting code.

Integration role:
- Common type foundation used by the firmware API layer and any code that needs exact command queue layout.

Risks:
- HSI headers are ABI-critical; mismatches with firmware would break protocol offload.
- This file is intentionally thin, so version skew would be hard to detect here alone.

Study notes:
- Use this as the entry point for understanding the raw firmware-visible structures before reading `qedi_fw_api.c`.
