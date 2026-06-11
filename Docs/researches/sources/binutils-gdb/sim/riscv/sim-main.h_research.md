# Research: sources/binutils-gdb/sim/riscv/sim-main.h

Source group: `group-000641-0dd236f04554`
Grouped report: `Docs/researches/groups/group-000641-0dd236f04554_research.md`

## `sources/binutils-gdb/sim/riscv/sim-main.h`
- Purpose: minimal RISC-V bridge header to shared sim base definitions.
- Important symbols/config: includes `sim-basics.h` and `sim-base.h`.
- Dependencies/integration: used by RISC-V sim sources for common simulator types.
- Risks/study notes: architecture-specific declarations live in `riscv-sim.h`, not here.
