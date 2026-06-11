# Research: sources/binutils-gdb/sim/msp430/local.mk

Source group: `group-000630-da1df6b97510`
Grouped report: `Docs/researches/groups/group-000630-da1df6b97510_research.md`

## `sources/binutils-gdb/sim/msp430/local.mk`
- Purpose: Automake fragment for the MSP430 simulator.
- Important symbols/config: links `msp430-sim.o` and `sim-resume.o` with common simulator and hardware-device objects; also overrides `modules.o` to ensure the target-local generated `modules.c` is used.
- Dependencies: no generated ISA pipeline is shown here; the simulator is built around the handwritten `msp430-sim.c`.
- Integration role: packages MSP430 runtime into `libsim.a` and a `run` helper binary.
- Risks: sparse build logic means more behavior is concentrated in the single large source file, which can make dependency boundaries less explicit.
- Study notes: useful mainly as confirmation that MSP430 execution is handwritten rather than igen/CGEN-generated in this subset.
