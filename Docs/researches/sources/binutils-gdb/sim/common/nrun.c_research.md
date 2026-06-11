# Research: sources/binutils-gdb/sim/common/nrun.c

Source group: `group-000599-c707187f4bd1`
Grouped report: `Docs/researches/groups/group-000599-c707187f4bd1_research.md`

## `sources/binutils-gdb/sim/common/nrun.c`
- Purpose: standalone simulator runner frontend that opens a simulator, loads a program, creates an inferior, resumes execution, and reports exit/stop status.
- Important symbols: global `sd`, signal handler `cntrl_c`, main flow through `sim_open`, `sim_load`, `sim_create_inferior`, `sim_resume`, `sim_stop_reason`, `sim_info`, and `sim_close`.
- Dependencies/integration: depends on BFD for program loading, simulator callback infrastructure, environment handling, and simulator signal translation.
- Risks/study notes: the single-step mode detection is buggy as written because `strcmp (myname - 4, "step")` subtracts 4 from the pointer instead of indexing to the filename suffix; control-C behavior differs between step and run modes, and return value semantics intentionally pass through either program exit code or terminating signal number.
