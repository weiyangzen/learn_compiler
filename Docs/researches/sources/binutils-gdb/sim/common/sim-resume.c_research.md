# Research: sources/binutils-gdb/sim/common/sim-resume.c

Source group: `group-000601-214b9dca69e1`
Grouped report: `Docs/researches/groups/group-000601-214b9dca69e1_research.md`

## `sources/binutils-gdb/sim/common/sim-resume.c`
- Purpose: generic resume/single-step orchestration around the engine’s setjmp/longjmp execution model.
- Important symbols: `sim_resume`, `has_stepped`, `engine->stepper`, `sim_events_schedule`, `sim_module_resume`, `sim_module_suspend`, `sim_engine_run`.
- Dependencies: event scheduler, engine state, optional `SIM_CPU_EXCEPTION_RESUME`.
- Integration role: sets up one-instruction stepping via a scheduled halt event, prepares modules, handles restart longjmps, preprocesses events, and re-enters the engine.
- Risks: depends on nonlocal control flow through `setjmp`/`longjmp`; comment preserves misspelled `siggnal`, and signal delivery intentionally happens only on first entry.
- Study notes: central control-flow file for run/resume semantics; read together with engine code and `sim-stop.c`.
