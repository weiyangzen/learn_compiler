# Research: sources/binutils-gdb/sim/rx/cpu.h

Source group: `group-000641-0dd236f04554`
Grouped report: `Docs/researches/groups/group-000641-0dd236f04554_research.md`

## `sources/binutils-gdb/sim/rx/cpu.h`
- Purpose: primary RX CPU/register ABI header.
- Important symbols/config: `regs_type` with GPRs, control registers, accumulator, and cycle-accurate extras; register index macros (`sp`, `pc`, `psw`, etc.); PSW/FPSW bit definitions; step-result encoding macros; global execution/decoder declarations.
- Dependencies/integration: shared by nearly every RX source; `regs` is global machine state.
- Risks/study notes: singleton design with many extern globals; cycle-accurate fields exist only under `CYCLE_ACCURATE`, so binary/layout assumptions must respect build flags.
