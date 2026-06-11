# Research: sources/bpf-next/drivers/scsi/bnx2fc/57xx_hsi_bnx2fc.h

Source group: `group-003189-fca1d2f2252c`
Grouped report: `Docs/researches/groups/group-003189-fca1d2f2252c_research.md`

## `sources/bpf-next/drivers/scsi/bnx2fc/57xx_hsi_bnx2fc.h`
- Purpose: host-side interface (HSI) schema for the Broadcom/QLogic 57xx FCoE offload engine: doorbells, work queue entries, completion entries, task contexts, hash-table entries, connection DB layout, and firmware request/response formats.
- Important symbols: endian-sensitive doorbell structs (`b577xx_doorbell*`), KWQE/KCQE payloads (`fcoe_kwqe_*`, `fcoe_kcqe`), task-context blocks (`fcoe_task_ctx_entry` and its subcontexts), queue elements (`fcoe_sqe`, `fcoe_cqe`, `fcoe_xfrqe`, `fcoe_confqe`), and hash/statistics records (`fcoe_hash_table_entry`, `fcoe_statistics_params`).
- Integration/risk/study notes: this header is the firmware ABI for `bnx2fc`; field order, widths, and endianness are critical. The code relies on comments like `$$KEEP_ENDIANNESS$$` rather than explicit packing/static size assertions, so any compiler/layout drift or accidental field edits would be high-risk.
