# Research: sources/bpf-next/drivers/scsi/aic94xx/aic94xx_reg_def.h

Source group: `group-003176-5cf88011176b`
Grouped report: `Docs/researches/groups/group-003176-5cf88011176b_research.md`

## `sources/bpf-next/drivers/scsi/aic94xx/aic94xx_reg_def.h`
Purpose: the hardware register map and scratch-memory layout contract for COM/DCH/CSEQ/LSEQ/EXSI/PCI-X blocks. Important content includes absolute base addresses, interrupt/status bits, OOB/PHY control fields, sequencer scratch offsets, and convenience macros like `LmSEQ_PHY_REG`, `CMnREQMBX`, `CSEQ_*`, and `LmSEQ_*`. Dependencies are purely preprocessor-level, but this file is the canonical ABI description that all register, dump, and sequencer-facing code depends on. Study note/risk: it is extremely offset-sensitive and mixes hardware semantics with comments documenting scratch overlays; duplicated constants such as `OCM_BASE_ADDR` must remain consistent across headers or subtle mismatches will follow.
