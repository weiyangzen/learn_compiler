# Research: sources/binutils-gdb/sim/example-synacor/example-synacor-sim.h

Source group: `group-000610-cf08f43f184a`
Grouped report: `Docs/researches/groups/group-000610-cf08f43f184a_research.md`

## `sources/binutils-gdb/sim/example-synacor/example-synacor-sim.h`
- Purpose: target-specific CPU payload definition for the example Synacor simulator.
- Important symbols/config: `struct example_sim_cpu` with 8 registers, a program counter, and an out-of-band stack pointer; `EXAMPLE_SIM_CPU(cpu)` casts `CPU_ARCH_DATA`.
- Dependencies/integration: included by the Synacor interpreter/glue to access per-CPU state stored in the generic simulator core.
- Risks: the stack pointer is explicitly outside the 16-bit guest address space by convention, so any code touching it must preserve that assumption.
- Study notes: only two target hooks are exposed here: `step_once` and `initialize_cpu`.
