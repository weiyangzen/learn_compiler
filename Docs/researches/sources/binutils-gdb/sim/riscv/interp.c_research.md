# Research: sources/binutils-gdb/sim/riscv/interp.c

Source group: `group-000641-0dd236f04554`
Grouped report: `Docs/researches/groups/group-000641-0dd236f04554_research.md`

## `sources/binutils-gdb/sim/riscv/interp.c`
- Purpose: top-level RISC-V simulator control flow and lifecycle wrapper.
- Important symbols/config: `sim_engine_run` infinite step/event loop; `sim_open` allocates arch state, selects default model name (`RV32G`/`RV64G`), sets little-endian target order and syscall map; `sim_create_inferior` sets PC and stack/env via `initialize_env`.
- Dependencies/integration: delegates actual decode/execute to `step_once` in `sim-main.c`, machine descriptions to `riscv_sim_machs`, state definitions to `riscv-sim.h`, and newlib syscall translation via `target-newlib-syscall.h`.
- Risks/study notes: defaults environment to `VIRTUAL_ENVIRONMENT`; memory is auto-created with `memory-size` if absent; cleanup path is careful but architecture logic is intentionally centralized elsewhere.
