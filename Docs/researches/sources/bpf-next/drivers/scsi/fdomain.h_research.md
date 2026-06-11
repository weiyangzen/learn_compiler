# Research: sources/bpf-next/drivers/scsi/fdomain.h

Source group: `group-003201-844aa65d2042`
Grouped report: `Docs/researches/groups/group-003201-844aa65d2042_research.md`

## `sources/bpf-next/drivers/scsi/fdomain.h`
- Purpose: shared register/bitfield definitions and public prototypes for the Future Domain core plus ISA/PCI wrappers.
- Important symbols/configuration: I/O region sizes, BIOS size, phase flag enum (`in_arbitration`, `in_selection`, `disconnect`, `aborted`, etc.), complete register map from `REG_SCSI_DATA` through `REG_FIFO_COUNT`, chip capability comments, PM macro `FDOMAIN_PM_OPS`, and exported constructors `fdomain_create()` / `fdomain_destroy()`.
- Dependencies/integration: the header is the ABI between `fdomain.c` and the bus-specific front-ends. Register constants are also the main hardware documentation embedded in code.
- Risks/study notes: many registers are overloaded read/write ports with chip-generation caveats documented only in comments, so any behavioral study should keep chip-type checks and comment markers `(@)` / `(#)` in sync with the data sheet assumptions.
