# Research: sources/binutils-gdb/sim/v850/v850-sim.h

Source group: `group-000667-d6f0eeb90bf2`
Grouped report: `Docs/researches/groups/group-000667-d6f0eeb90bf2_research.md`

## `sources/binutils-gdb/sim/v850/v850-sim.h`
- Purpose: central architecture header for the V850 simulator. It defines simulator CPU/register state, legacy decode compatibility macros, special-register aliases, sign-extension helpers, tracing macros, and helper declarations.
- Important symbols: `struct simops` opcode table entry; `v850_regs` and `struct v850_sim_cpu`; global `simulator`; legacy decode buffer `OP[4]`; compatibility macros `SAVE_1/SAVE_2/COMPAT_1/COMPAT_2`; register aliases like `PC`, `SP`, `PSW`, `EIPC`; FPU/MPU register bitfields and status macros; `enum op_types`.
- Dependencies: includes [`simops.h`](sources/binutils-gdb/sim/v850/simops.h); assumes simulator framework types/macros like `SIM_DESC`, `STATE_CPU`, `CPU_ARCH_DATA`, tracing helpers, `BIT32`, and `UNSIGNED64` exist elsewhere.
- Integration role: this is the bridge between generic simulator infrastructure and V850-specific semantics. `simops.c` is effectively written against this macro API rather than raw structs.
- Risks: extensive macro aliasing hides reads/writes and hardwires CPU 0 in old-style helpers; compatibility macros show the codebase still carries a legacy semantic-table path; some macros reference symbols not visible here (`State.MD`, `MOD_E`, `MOD_S`), so correctness depends on broader include context.
- Study notes: understanding this file first makes `simops.c` much easier to read. Most architectural side effects are just writes through these aliases.
