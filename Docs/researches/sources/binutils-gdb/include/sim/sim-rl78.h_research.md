# Research: sources/binutils-gdb/include/sim/sim-rl78.h

Source group: `group-000491-9471633db522`
Grouped report: `Docs/researches/groups/group-000491-9471633db522_research.md`

## `sources/binutils-gdb/include/sim/sim-rl78.h`
- Purpose: RL78 simulator/GDB register numbering.
- Important symbols: banked `r0`-`r7` for four banks, plus PSW/segment/PC/stack and memory control registers, ending with `sim_rl78_num_regs`.
- Integration role: exposes RL78 banked register file explicitly to tooling.
- Risks/study notes: debugger code must understand bank selection versus physical enum positions; the comment header says `sim-rx.h`, which is likely a copy/paste mistake and worth treating as non-semantic noise.
