# Research: sources/binutils-gdb/gdb/tic6x-tdep.h

Source group: `group-000394-0aa5e7ae9043`
Grouped report: `Docs/researches/groups/group-000394-0aa5e7ae9043_research.md`

## `sources/binutils-gdb/gdb/tic6x-tdep.h`
Purpose: shared TI C6x register numbering/constants and per-architecture tdep storage. Important symbols: fixed regnums such as `TIC6X_A4_REGNUM`, `TIC6X_RA_REGNUM`, `TIC6X_SP_REGNUM`, `TIC6X_PC_REGNUM`, `TIC6X_INST_SWE`, exported breakpoint byte arrays, and `tic6x_gdbarch_tdep` fields `syscall_next_pc`, `breakpoint`, `has_gp`. Dependencies: `gdbarch.h` and frame-info types used by the callback pointer. Integration: consumed by both generic C6x support and Linux-specific overlay code. Risks/study notes: several source files assume these numeric assignments exactly match ABI and target-description numbering.
