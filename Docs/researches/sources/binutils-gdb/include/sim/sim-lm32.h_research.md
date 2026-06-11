# Research: sources/binutils-gdb/include/sim/sim-lm32.h

Source group: `group-000491-9471633db522`
Grouped report: `Docs/researches/groups/group-000491-9471633db522_research.md`

## `sources/binutils-gdb/include/sim/sim-lm32.h`
- Purpose: LM32 simulator/GDB register numbering.
- Important symbols: full register enum including GPRs, ABI aliases (`GP`, `FP`, `SP`, `RA`), exception/base registers, interrupt state, and `SIM_LM32_NUM_REGS`.
- Integration role: shared register index contract.
- Risks/study notes: enum includes architectural state beyond GPRs, so serialization code must size/register-format carefully.
