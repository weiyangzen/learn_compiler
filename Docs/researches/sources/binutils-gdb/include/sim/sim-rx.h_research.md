# Research: sources/binutils-gdb/include/sim/sim-rx.h

Source group: `group-000491-9471633db522`
Grouped report: `Docs/researches/groups/group-000491-9471633db522_research.md`

## `sources/binutils-gdb/include/sim/sim-rx.h`
- Purpose: RX simulator/GDB register numbering.
- Important symbols: `sim_rx_regnum` for `r0`-`r15`, user/interrupt SPs, status/PC, interrupt base, backup PSW/PC, fast interrupt vector, FPSW, accumulator, and total count.
- Integration role: stable numeric mapping for simulator register access.
- Risks/study notes: mixes integer, control, floating-status, and accumulator state in one contiguous enum.
