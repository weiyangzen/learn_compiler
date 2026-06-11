# Research: sources/binutils-gdb/sim/common/cgen-run.c

Source group: `group-000598-ad0dd5c8976c`
Grouped report: `Docs/researches/groups/group-000598-ad0dd5c8976c_research.md`

## `sources/binutils-gdb/sim/common/cgen-run.c`
- Purpose: generic `sim_resume` and engine dispatch loop for CGEN simulators.
- Important symbols/config: `sim_resume`, `engine_run_1`, `engine_run_n`, `prime_cpu`, step event handler `has_stepped`, fast/full engine selection via `cgen_get_fast_p`.
- Dependencies/integration: coordinates event scheduling, module resume/suspend, optional scache flush, `setjmp`/`longjmp` engine control, and per-CPU engine function pointers from `CGEN_CPU`.
- Risks: `fast_p` is cached statically after first computation; changing profiling/tracing later may not re-evaluate it. Behavior also depends on open mode and CPU count.
- Study notes: this is the canonical CGEN execution loop, contrasting with BPF’s custom interpreter loop.
