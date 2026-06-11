# Research: sources/binutils-gdb/gdb/tilegx-tdep.h

Source group: `group-000394-0aa5e7ae9043`
Grouped report: `Docs/researches/groups/group-000394-0aa5e7ae9043_research.md`

## `sources/binutils-gdb/gdb/tilegx-tdep.h`
Purpose: shared TILE-Gx register numbering and sizing constants. Important symbols: `enum tilegx_regnum` covering 56 easy registers, special network/zero regs, `TILEGX_PC_REGNUM`, `TILEGX_FAULTNUM_REGNUM`, and `tilegx_reg_size = 8`. Dependencies: none beyond consumers including the header. Integration: used by both generic and Linux/native TILE-Gx implementations to keep register maps and ABI code consistent. Risks/study notes: many tables in the visible `.c` files depend on these ordinal values matching hardware/kernel interfaces exactly.
