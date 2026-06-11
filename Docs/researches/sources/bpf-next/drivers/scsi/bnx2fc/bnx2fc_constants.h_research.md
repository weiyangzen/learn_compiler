# Research: sources/bpf-next/drivers/scsi/bnx2fc/bnx2fc_constants.h

Source group: `group-003189-fca1d2f2252c`
Grouped report: `Docs/researches/groups/group-003189-fca1d2f2252c_research.md`

## `sources/bpf-next/drivers/scsi/bnx2fc/bnx2fc_constants.h`
- Purpose: protocol/firmware constants for the FCoE HSI: versioning, KWQE/KCQE opcodes, completion codes, timer units, task state enums, task types, connection type, and firmware error codes.
- Important symbols: HSI version (`FCOE_HSI_MAJOR_VERSION`, `FCOE_HSI_MINOR_VERSION`), firmware opcodes/status codes, task TX/RX state values consumed when initializing or decoding task contexts, and the large `FCOE_ERROR_CODE_*` catalog used by unsolicited error reporting.
- Integration/risk/study notes: this is the semantic companion to `57xx_hsi_bnx2fc.h`; if these enums drift from firmware, command submission and completion decoding break even if struct layout remains valid.
