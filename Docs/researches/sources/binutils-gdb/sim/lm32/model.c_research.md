# Research: sources/binutils-gdb/sim/lm32/model.c

Source group: `group-000620-0ff037925b66`
Grouped report: `Docs/researches/groups/group-000620-0ff037925b66_research.md`

## `sources/binutils-gdb/sim/lm32/model.c`
Machine-generated LM32 CGEN model glue for simulator setup and optional profiling/timing. Almost every `model_lm32_*` handler ignores decoded fields and charges one `UNIT_LM32_U_EXEC` cycle via `lm32bf_model_lm32_u_exec`; `lm32_timing[]` maps each `LM32BF_INSN_*` enum to that unit/timing, so the visible model is effectively a uniform single-cycle profile. Non-profiling integration is in `lm32_model_init`, `lm32bf_prepare_run`, `lm32_init_cpu`, and `lm32_mach`, which wire register accessors, PC accessors, engine functions, IDATA lookup, and machine properties into libsim. Main risk/study note: because this file is generated and timing is flat, any LM32 pipeline/latency realism must come from CGEN inputs or other helpers, not hand-edits here.
