# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/haswellx/pipeline.json

Source group: `group-004490-81e953d24213`
Grouped report: `Docs/researches/groups/group-004490-81e953d24213_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/haswellx/pipeline.json`
- Purpose: primary raw core-pipeline event catalog for Haswell-X, covering clocks, branches, uops, machine clears, recovery, frontend stalls, load blocking, and resource stalls.
- Important symbols/config: major families are `CPU_CLK_*`, `INST_RETIRED.*`, `BR_INST_*`, `BR_MISP_*`, `CYCLE_ACTIVITY.*`, `ILD_STALL.*`, `MACHINE_CLEARS.*`, `RESOURCE_STALLS.*`, `UOPS_DISPATCHED_PORT.*`, `UOPS_EXECUTED.*`, `UOPS_ISSUED.*`, and `UOPS_RETIRED.*`; metadata includes `AnyThread`, `CounterMask`, `Invert`, `EdgeDetect`, `PEBS`, and fixed-counter assignments.
- Dependencies: many derived metrics in `hsx-metrics.json` are built directly on these events; fixed counters (`INST_RETIRED.ANY`, `CPU_CLK_UNHALTED.THREAD`, `CPU_CLK_UNHALTED.REF_TSC`) are especially foundational.
- Integration role: this is the core execution-side substrate for Topdown analysis, IPC/CPI, branch prediction metrics, port-pressure metrics, frontend/back-end stall attribution, and SMT-aware helpers.
- Risks: many events carry explicit errata (`HSD*`, `HSM*`); several names differ only by thread/core scope or aliasing (`CPU_CLK_THREAD_UNHALTED.*` vs `CPU_CLK_UNHALTED.*`), so misuse can silently skew ratios; `CounterMask`/`Invert` combinations encode meaning, not just filtering, so downstream consumers must preserve them exactly.
- Study notes: to understand `hsx-metrics.json`, start here with the fixed clocks, `UOPS_RETIRED.RETIRE_SLOTS`, `UOPS_ISSUED.ANY`, `IDQ`/frontend-related stall signals, `RESOURCE_STALLS.SB`, and the branch/machine-clear events; those are the backbone of the Topdown formulas.
