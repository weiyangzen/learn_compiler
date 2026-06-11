# Research: sources/binutils-gdb/sim/common/sim-engine.c

Source group: `group-000600-fbec077559ec`
Grouped report: `Docs/researches/groups/group-000600-fbec077559ec_research.md`

## `sources/binutils-gdb/sim/common/sim-engine.c`
- Purpose: generic stop/restart/abort engine built around `setjmp`/`longjmp` state in `sim_engine`.
- Important symbols: `sim_engine_get_run_state`, `sim_engine_set_run_state`, `sim_engine_halt`, `sim_engine_restart`, `sim_engine_abort`, `sim_engine_vabort`, `sim_engine_last_cpu_nr`, `sim_engine_next_cpu_nr`, and `sim_install_engine`.
- Dependencies/integration: uses `STATE_ENGINE(sd)` from `sim-base`, optional exception hooks, and is expected to be wrapped by simulator main-loop code that establishes the jump buffer.
- Risks: `sim_engine_last_cpu_nr` and `sim_engine_next_cpu_nr` compute indices by subtracting separately allocated `sim_cpu *` pointers, which is undefined unless CPUs are contiguous; `nr_cpus` is initialized to `MAX_NR_PROCESSORS`, not an actual allocated count.
- Study notes: if no jump buffer is active, abort/halt paths fall back to simulator I/O error reporting and process abort behavior.
