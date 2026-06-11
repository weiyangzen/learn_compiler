# Research: sources/binutils-gdb/sim/common/sim-engine.h

Source group: `group-000600-fbec077559ec`
Grouped report: `Docs/researches/groups/group-000600-fbec077559ec_research.md`

## `sources/binutils-gdb/sim/common/sim-engine.h`
- Purpose: declares the engine state object and the control-flow API for halting, restarting, aborting, and running the simulator.
- Important symbols: `struct _sim_engine`, jump return codes (`sim_engine_*_jmpval`), halt/restart hooks, and `sim_engine_run` contract.
- Dependencies/integration: referenced by simulator resume loops and by subsystems like `sim-core` that need to stop execution on faults.
- Risks: default `SIM_ENGINE_HALT_HOOK` writes the supplied `cia` into the last CPU PC and is explicitly incompatible with some exception-hook schemes; callers must respect the setjmp/longjmp protocol.
- Study notes: the header documents the intended main-loop sequencing around `sim_events`.
