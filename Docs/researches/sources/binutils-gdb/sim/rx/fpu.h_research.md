# Research: sources/binutils-gdb/sim/rx/fpu.h

Source group: `group-000641-0dd236f04554`
Grouped report: `Docs/researches/groups/group-000641-0dd236f04554_research.md`

## `sources/binutils-gdb/sim/rx/fpu.h`
- Purpose: public API for RX FPU emulation.
- Important symbols/config: `fp_t` typedef and arithmetic/comparison/conversion prototypes.
- Dependencies/integration: included by RX instruction semantics code outside this manifest subset.
- Risks/study notes: interface is scalar and stateful through global `regs`, not pure-functional from a simulator-design perspective.
