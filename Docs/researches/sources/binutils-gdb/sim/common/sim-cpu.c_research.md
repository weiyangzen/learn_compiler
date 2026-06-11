# Research: sources/binutils-gdb/sim/common/sim-cpu.c

Source group: `group-000600-fbec077559ec`
Grouped report: `Docs/researches/groups/group-000600-fbec077559ec_research.md`

## `sources/binutils-gdb/sim/common/sim-cpu.c`
- Purpose: common CPU object allocation, teardown, and PC access utilities.
- Important symbols: `sim_cpu_alloc_all_extra`, `sim_cpu_alloc_extra`, `sim_cpu_free_all`, `sim_cpu_free`, `sim_pc_get`, and `sim_pc_set`.
- Dependencies/integration: allocates `sim_cpu` plus optional target/CGEN arch payload, and is used by higher-level simulator startup/shutdown paths.
- Risks: allocation only zeroes storage and optional `arch_data`; fields like `CPU_STATE`, `CPU_INDEX`, PC hooks, and machine/model pointers must be initialized elsewhere before use.
- Study notes: `ncpus == 0` means “allocate up to `MAX_NR_PROCESSORS`”, so runtime CPU count defaults to build-time max.
