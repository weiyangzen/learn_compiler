# Research: sources/binutils-gdb/include/sim/sim-bfin.h

Source group: `group-000491-9471633db522`
Grouped report: `Docs/researches/groups/group-000491-9471633db522_research.md`

## `sources/binutils-gdb/include/sim/sim-bfin.h`
- Purpose: Blackfin simulator/GDB register numbering.
- Important symbols: exhaustive `enum sim_bfin_regnum` covering general, pointer, index, modifier, base/length, accumulators, status, loop, cycle, syscall, and address pseudo-registers.
- Integration role: stabilizes register indices across simulator and debugger interfaces.
- Risks/study notes: enum mixes real architectural registers with metadata-like addresses (`TEXT_ADDR`, `DATA_ADDR`), so consumers must distinguish semantic classes.
