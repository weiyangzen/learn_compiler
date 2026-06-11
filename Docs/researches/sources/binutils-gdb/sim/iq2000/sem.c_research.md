# Research: sources/binutils-gdb/sim/iq2000/sem.c

Source group: `group-000619-fd996f31d0fb`
Grouped report: `Docs/researches/groups/group-000619-fd996f31d0fb_research.md`

## `sources/binutils-gdb/sim/iq2000/sem.c`
Purpose: machine-generated per-instruction semantic functions for IQ2000, one C function per opcode plus a semantic-function table initializer.

Important symbols/configuration: `SEM_FN_NAME(iq2000bf,...)` produces either full or fast variants depending on `FAST_P`; `sem_fns[]` maps `IQ2000BF_INSN_*` enums to handlers; `SEM_FN_NAME(iq2000bf,init_idesc_table)` installs handlers into `IDESC`.

Dependencies: `sim-main.h`, `cgen-mem.h`, `cgen-ops.h`, CGEN semantic macros, and the same helper layer used by `sem-switch.c`.

Integration role: non-switch semantic backend. Decoder/IDESC initialization points semantic calls here when function-pointer dispatch is used.

Risks: same visible behavioral gaps as `sem-switch.c` because many instructions are explicit no-ops; generated duplication means bugs must usually be fixed in the CGEN source, not here; handler validity depends on `CGEN_INSN_MACH_HAS_P`, so bad machine metadata would silently route to `x_invalid`.

Study notes: this file is easier to read than `sem-switch.c` because each instruction is isolated. `x_invalid`, `x_before`, `x_after`, `x_chain`, and `x_begin` are virtual instructions used by the execution engine, not ISA-visible instructions.
