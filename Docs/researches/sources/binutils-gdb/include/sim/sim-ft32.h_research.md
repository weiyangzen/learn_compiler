# Research: sources/binutils-gdb/include/sim/sim-ft32.h

Source group: `group-000491-9471633db522`
Grouped report: `Docs/researches/groups/group-000491-9471633db522_research.md`

## `sources/binutils-gdb/include/sim/sim-ft32.h`
- Purpose: FT32 simulator/GDB register numbering.
- Important symbols: `FT32_FP_REGNUM`, `FT32_SP_REGNUM`, `FT32_R0_REGNUM`, `FT32_R1_REGNUM`, `FT32_CC_REGNUM = 31`, `FT32_PC_REGNUM = 32`, `FT32_NUM_REGS = 33`.
- Integration role: defines compact fixed numbering for a relatively small register set.
- Risks/study notes: sparse explicit assignments mean callers should not infer contiguous semantic groupings from early enum order alone.
