# Research: sources/binutils-gdb/sim/lm32/sem-switch.c

Source group: `group-000620-0ff037925b66`
Grouped report: `Docs/researches/groups/group-000620-0ff037925b66_research.md`

## `sources/binutils-gdb/sim/lm32/sem-switch.c`
Machine-generated threaded/switch-dispatch execution core for LM32 semantics, used when labels/switch bodies are emitted instead of per-instruction function calls. The `DEFINE_LABELS` block preloads `CPU_IDESC(...).sem_fast_lab`/`sem_full_lab`, and `DEFINE_SWITCH` expands one big dispatcher with special virtual instructions (`X_*`) plus concrete instruction bodies using `ARGBUF`, `SEM_*` branch macros, `GETMEM*`/`SETMEM*`, and helpers like `lm32bf_divu_insn`, `lm32bf_break_insn`, `lm32bf_user_insn`. Integration role is hot-path execution, including SCACHE/PBB chaining (`WITH_SCACHE_PBB[_LM32BF]`) and `FAST_P` trace elision. Risks: generated duplication with `sem.c` means behavior changes must stay generator-driven; branch instructions also rely on `abuf->written` side bits for profiling/cache behavior, so subtle instrumentation bugs can hide there.
