# Research: sources/binutils-gdb/include/sim/sim-cr16.h

Source group: `group-000491-9471633db522`
Grouped report: `Docs/researches/groups/group-000491-9471633db522_research.md`

## `sources/binutils-gdb/include/sim/sim-cr16.h`
- Purpose: CR16 simulator/GDB register numbering and register-count constants.
- Important symbols: `enum sim_cr16_regs` for GPRs and control/state registers; counts like `SIM_CR16_NR_R_REGS`, `SIM_CR16_NR_CR_REGS`.
- Integration role: shared numeric contract plus summary counts for array sizing/iteration.
- Risks/study notes: separate count constants imply simulator internals may partition register banks; code must not assume enum tail equals total architectural register count.
