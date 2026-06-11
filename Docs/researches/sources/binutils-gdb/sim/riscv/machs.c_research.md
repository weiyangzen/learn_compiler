# Research: sources/binutils-gdb/sim/riscv/machs.c

Source group: `group-000641-0dd236f04554`
Grouped report: `Docs/researches/groups/group-000641-0dd236f04554_research.md`

## `sources/binutils-gdb/sim/riscv/machs.c`
- Purpose: static machine/model registry for RV32/RV64/RV128 variants.
- Important symbols/config: empty hooks `riscv_model_init`, `riscv_init_cpu`, `riscv_prepare_run`; `rv32_models`/`rv64_models`/`rv128_models` generated from `model_list.def`; `riscv_sim_machs[]` ordered largest-to-smallest XLEN.
- Dependencies/integration: uses GNU sim `SIM_MACH`/`SIM_MODEL` tables and `WITH_TARGET_WORD_BITSIZE`; `sim_open` exposes `riscv_sim_machs`.
- Risks/study notes: model init hooks currently do nothing, so extension differences are mostly inferred later from selected model name and `misa` setup.
