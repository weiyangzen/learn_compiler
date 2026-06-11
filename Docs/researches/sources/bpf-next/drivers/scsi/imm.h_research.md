# Research: sources/bpf-next/drivers/scsi/imm.h

Source group: `group-003209-7c58dc056023`
Grouped report: `Docs/researches/groups/group-003209-7c58dc056023_research.md`

## `sources/bpf-next/drivers/scsi/imm.h`
- Purpose: hardware constants, mode definitions, low-level I/O macros, and small helpers for `imm.c`.
- Important symbols/config: mode IDs (`IMM_AUTODETECT` through `IMM_EPP_32`), timing constants (`IMM_BURST_SIZE`, `IMM_SELECT_TMO`, `IMM_SPIN_TMO`), connect-mode constants, raw register access macros (`r_dtr`, `w_ctr`, etc.), and `imm_scsi_pointer()` for per-command private storage.
- Dependencies: parport-era kernel headers, direct x86 I/O accessors, and SCSI host definitions.
- Integration role: the C file depends on this header for all bus-level register operations and for translating `scsi_cmnd` private storage into `struct scsi_pointer`.
- Risks/study notes: nearly all hardware access is macro-based and side-effectful, so debugging requires following register writes carefully; `IMM_MODE_STRING` is the human-facing decode table used by proc output and probe logging.
