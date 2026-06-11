# Research: sources/bpf-next/tools/perf/pmu-events/arch/powerpc/power10/pipeline.json

Source group: `group-004452-9b061a9f9954`
Grouped report: `Docs/researches/groups/group-004452-9b061a9f9954_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/powerpc/power10/pipeline.json`
- Purpose: main POWER10 raw-event catalog for pipeline behavior: dispatch stalls, issue stalls, execution stalls, completion stalls, LSU/VSU finish, flushes, and some nest/TLB maintenance events.
- Important symbols/config: the core families are `PM_DISP_STALL_*`, `PM_EXEC_STALL_*`, `PM_CMPL_STALL_*`, `PM_LSU_*`, `PM_VSU_*`, `PM_FLUSH*`, `PM_BR_*`, and dispatch superslice counters. All use `EventCode` + `EventName` + `BriefDescription`.
- Dependencies: `metrics.json` heavily depends on this file; many derived metric names are direct wrappers over these raw events. The tail of the file includes long-code L2/NCU TLBIE events with special scaling notes in descriptions.
- Integration role: this is the primary source for microarchitectural attribution in POWER10 `perf` analysis; it provides the raw pieces behind CPI decomposition and frontend/backend stall diagnostics.
- Risks: several names differ only slightly (`PM_DISP_HELD_*` vs `PM_DISP_STALL_HELD_*`), so formula wiring is error-prone. The file mixes thread-pipeline events with L2/NCU maintenance events, which increases semantic spread inside one catalog.
- Study notes: read it by pipeline stage. Dispatch events explain why work could not enter execution, execution events explain where the oldest instruction waited, and completion events explain why finished work could not retire.
