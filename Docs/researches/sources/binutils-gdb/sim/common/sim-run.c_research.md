# Research: sources/binutils-gdb/sim/common/sim-run.c

Source group: `group-000601-214b9dca69e1`
Grouped report: `Docs/researches/groups/group-000601-214b9dca69e1_research.md`

## `sources/binutils-gdb/sim/common/sim-run.c`
- Purpose: minimal generic instruction execution loop for simulators using `idecode_issue` and event ticking.
- Important symbols: `sim_engine_run`, `IMEM32(cia)`, `idecode_issue`, `sim_events_tick`, `sim_events_process`, `CPU_PC_GET`/`CPU_PC_SET`.
- Dependencies: target instruction memory accessor macro and decoder/semantics infrastructure.
- Integration role: default engine loop: fetch instruction, decode/execute, then process pending events after updating PC.
- Risks: hardwired to CPU 0 and `IMEM32`; other targets likely override or depend on compatible generated macros; no explicit stop condition except event/engine longjmp path.
- Study notes: good high-level execution skeleton, but real instruction semantics are elsewhere.
