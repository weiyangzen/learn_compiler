# Research: sources/binutils-gdb/sim/common/cgen-accfp.c

Source group: `group-000598-ad0dd5c8976c`
Grouped report: `Docs/researches/groups/group-000598-ad0dd5c8976c_research.md`

## `sources/binutils-gdb/sim/common/cgen-accfp.c`
- Purpose: installs “accurate” floating-point operations for CGEN simulators using the shared `sim_fpu` library instead of native host FP shortcuts.
- Important symbols/config: per-mode wrappers like `addsf`, `divdf`, `cmpsf`, conversions like `floatsisf`, `fixdfdi`; initializer `cgen_init_accurate_fpu`.
- Dependencies/integration: depends on `sim_fpu_*` encode/decode/arith APIs and fills a dynamically allocated `CGEN_FP_OPS` vtable in `CGEN_FPU`.
- Risks: comment admits a small leak because the allocated ops table is not freed by `sim_close`; some declared operations in `CGEN_FP_OPS` are left unset here.
- Study notes: this file is the concrete backend behind the abstract FP hooks declared in `cgen-fpu.h`.
