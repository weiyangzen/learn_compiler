# Research: sources/bpf-next/drivers/scsi/aic94xx/aic94xx_reg.c

Source group: `group-003176-5cf88011176b`
Grouped report: `Docs/researches/groups/group-003176-5cf88011176b_research.md`

## `sources/bpf-next/drivers/scsi/aic94xx/aic94xx_reg.c`
Purpose: generic register access layer for MMIO or legacy I/O-port mode, including sliding-window translation for MBAR0. Important symbols are the raw byte/word/dword read/write helpers, `asd_move_swb()`, generated `asd_read_reg_*`/`asd_write_reg_*`, and the string transfer helpers `asd_read_reg_string`/`asd_write_reg_string`. Dependencies are PCI config-space access and `MBAR0_SWB_SIZE`/window-base state from `aic94xx_hwi.c`; integration role is the only path most other files use to touch device registers. Risk/study note: all window movement is serialized by `iolock`, which is necessary for correctness but makes SWB paging a shared bottleneck; the split between locked public helpers and unlocked `__asd_*` helpers means callers must respect the intended locking contract.
