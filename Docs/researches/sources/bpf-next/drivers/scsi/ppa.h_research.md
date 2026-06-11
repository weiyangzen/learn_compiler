# Research: sources/bpf-next/drivers/scsi/ppa.h

Source group: `group-003253-04cce0998fc4`
Grouped report: `Docs/researches/groups/group-003253-04cce0998fc4_research.md`

## `sources/bpf-next/drivers/scsi/ppa.h`
- Purpose: private hardware/protocol header for the PPA driver, defining modes, timeouts, register-access macros, connection flags, and the `ppa_engine()` prototype.
- Important symbols/config: mode constants `PPA_*`, `PPA_MODE_STRING`, timeout/burst constants, `IN_EPP_MODE`, `CONNECT_*`, and the `r_*`/`w_*` raw I/O macros over parport register offsets.
- Dependencies: classic kernel/parport/SCSI headers plus `asm/io.h`; this is tightly coupled to x86-style port I/O semantics.
- Integration role: concentrates the transport-specific constants used throughout `ppa.c`, especially for autodetection and nibble/PS2/EPP transfer selection.
- Risks: macro-heavy register access has no type safety and hides side effects; `PPA_MODE_STRING` is defined in a header as a TU-local static array; timing constants are fixed compile-time heuristics for fragile hardware behavior.
- Study notes: this file is best read before `ppa.c` to decode magic values like controller writes and mode checks; it is effectively the protocol legend for the driver.
