# Research: sources/bpf-next/drivers/scsi/bnx2fc/bnx2fc_debug.c

Source group: `group-003189-fca1d2f2252c`
Grouped report: `Docs/researches/groups/group-003189-fca1d2f2252c_research.md`

## `sources/bpf-next/drivers/scsi/bnx2fc/bnx2fc_debug.c`
- Purpose: runtime logging helpers for IO-, target-, and HBA-scoped messages.
- Important symbols: `BNX2FC_IO_DBG`, `BNX2FC_TGT_DBG`, and `BNX2FC_HBA_DBG` gate logging on `bnx2fc_debug_level` and format via `shost_printk` when an FC host is available, otherwise `pr_info`.
- Integration/risk/study notes: logging is lightweight and context-aware, but it assumes partially initialized object graphs can be null and explicitly falls back. These helpers are widely used in the visible ELS/FCoE/HWI code for tracing recovery flows.
