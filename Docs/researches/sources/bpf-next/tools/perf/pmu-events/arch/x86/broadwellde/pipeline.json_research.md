# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/broadwellde/pipeline.json

Source group: `group-004467-c3a997a3cd64`
Grouped report: `Docs/researches/groups/group-004467-c3a997a3cd64_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/broadwellde/pipeline.json`
- Purpose: defines the core execution/retirement/branch/pipeline event catalog for Broadwell-DE; this is the main dependency base for TMA formulas.
- Important fields: `EventName`, `EventCode`, `UMask`, `Counter`, plus pervasive use of `AnyThread`, `CounterMask`, `EdgeDetect`, `Invert`, `PEBS`, and occasional `Errata`.
- Key symbols/configuration: includes branch execution/retirement/mispredict families (`BR_INST_*`, `BR_MISP_*`), clock/reference counters (`CPU_CLK_UNHALTED.*`, `CPU_CLK_THREAD_UNHALTED.*`), cycle-activity stall buckets (`CYCLE_ACTIVITY.*`), retirement and issue counters (`INST_RETIRED.*`, `UOPS_ISSUED.*`, `UOPS_RETIRED.*`, `UOPS_EXECUTED.*`), dispatch-port usage (`UOPS_DISPATCHED_PORT.*`), assists/blocks (`LD_BLOCKS*`, `OTHER_ASSISTS.ANY_WB_ASSIST`), and backend resource pressure (`RESOURCE_STALLS.*`, `RS_EVENTS.*`).
- Dependencies: `bdwde-metrics.json` references this file extensively for IPC/CPI, top-down categories, branch metrics, port-utilization, backend/memory/core-bound splits, and microcode-related heuristics.
- Integration role: acts as the foundational raw PMU schema for this architecture; other JSONs extend it with domain-specific events, but most derived metrics depend on these names.
- Risks: many events have subtly different per-thread vs any-thread semantics, fixed vs programmable counters, or cycle vs count meanings; some formulas rely on alias-equivalent names (`CYCLE_ACTIVITY.*` variants) and on thresholded/inverted encodings that must be programmed exactly.
