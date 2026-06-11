# Research: sources/binutils-gdb/include/sim/sim-m32c.h

Source group: `group-000491-9471633db522`
Grouped report: `Docs/researches/groups/group-000491-9471633db522_research.md`

## `sources/binutils-gdb/include/sim/sim-m32c.h`
- Purpose: M32C simulator/GDB register numbering.
- Important symbols: `enum m32c_sim_reg` covers banked general/address registers, user/interrupt stack pointers, program/status registers, vector table, and DMA/debug registers.
- Integration role: exposes banked register model to debugger/simulator code.
- Risks/study notes: banked registers are first-class enum members, so consumers must know current bank semantics elsewhere; no count macros beyond enum terminator.
