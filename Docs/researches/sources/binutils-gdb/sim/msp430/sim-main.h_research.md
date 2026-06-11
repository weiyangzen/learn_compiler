# Research: sources/binutils-gdb/sim/msp430/sim-main.h

Source group: `group-000630-da1df6b97510`
Grouped report: `Docs/researches/groups/group-000630-da1df6b97510_research.md`

## `sources/binutils-gdb/sim/msp430/sim-main.h`
- Purpose: minimal umbrella header for MSP430 simulator sources.
- Important symbols/config: only includes `sim-basics.h` and `sim-base.h`.
- Dependencies: generic simulator framework.
- Integration role: provides common simulator types/macros to `msp430-sim.c`.
- Risks: none visible.
- Study notes: like Moxie, MSP430 does not need the extra generated-code hook machinery seen in MN10300.
