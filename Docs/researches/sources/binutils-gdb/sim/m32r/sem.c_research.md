# Research: sources/binutils-gdb/sim/m32r/sem.c

Source group: `group-000624-985f2fa1c384`
Grouped report: `Docs/researches/groups/group-000624-985f2fa1c384_research.md`

## `sources/binutils-gdb/sim/m32r/sem.c`
- Purpose: machine-generated per-instruction semantic function backend for `m32rbf`. It expresses the same instruction behavior as `sem-switch.c`, but as individual `SEM_FN_NAME(m32rbf, ...)` functions and a registration table instead of an inline dispatch switch.
- Important symbols/config: `WANT_CPU m32rbf`; `FAST_P` changes symbol names and suppresses tracing; `GET_ATTR` reads instruction attributes from `abuf->idesc->attrs`; `sem_fns[]` maps `M32RBF_INSN_*` to semantic functions; `m32rbf_init_idesc_table` installs either `sem_full` or `sem_fast` handlers and falls back to `x_invalid` when the instruction is not valid for the active machine.
- Dependencies: `sim-main.h`, `cgen-mem.h`, `cgen-ops.h`; decode storage in `ARGBUF`; IDESC table state; machine-compatibility helpers like `CGEN_INSN_VIRTUAL_P` and `CGEN_INSN_MACH_HAS_P`; the same low-level memory, arithmetic, branch, and trap helpers used in the switch engine.
- Integration role: this file is the function-pointer semantic implementation used to populate the CPU’s decode/dispatch table. It is the non-switch form of execution semantics and is likely selected depending on build/runtime engine configuration.
- Risks: it duplicates the same semantic content as `sem-switch.c`, so divergence would be dangerous, but generation should keep them aligned. The `valid_p` gate in `init_idesc_table` is critical: unsupported instructions silently route to `x_invalid`. As in the switch form, `abuf->written` is observable state for later profiling/model code, so conditional-write bookkeeping is part of the ABI between semantics and timing.
- Study notes: compare this file with `modelx.c` when investigating profiling or cycle-model issues. The most informative places are conditional branches, `div`/`rem` zero-divisor handling, `trap`/`rte` control-register choreography, accumulator operations, and post-update memory ops, because those are where semantic side effects and model-side resource references interact most tightly.
