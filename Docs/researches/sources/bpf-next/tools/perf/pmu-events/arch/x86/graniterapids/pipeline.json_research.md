# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/graniterapids/pipeline.json

Source group: `group-004487-a2c77989399a`
Grouped report: `Docs/researches/groups/group-004487-a2c77989399a_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/graniterapids/pipeline.json`

Purpose: primary Granite Rapids core-pipeline event catalog. It covers arithmetic unit activity, branch retirement and misprediction, clocks, stall/bound signals, decode/LSD behavior, retirement, Topdown slots, and uop flow.

Important symbols/configuration:
- Architectural fixed-counter aliases appear explicitly: `INST_RETIRED.ANY`, `CPU_CLK_UNHALTED.THREAD`, `CPU_CLK_UNHALTED.REF_TSC`, `TOPDOWN.SLOTS`. Programmable counterparts exist as `*_P` events.
- Branch families are dense and systematic:
  - `BR_INST_RETIRED.*` on `0xc4`
  - `BR_MISP_RETIRED.*` on `0xc5`
  - “`*_COST`” variants add PEBS-oriented latency semantics and sometimes `RetirementLatencyMin/Mean/Max`.
- Clocking/wait-state events distinguish core cycles, reference cycles, distributed-per-hyperthread cycles, and low-power wait states (`C01`, `C02`, `C0_WAIT`, `PAUSE`).
- Stall/bound families use `CounterMask`, `Invert`, and `EdgeDetect` heavily:
  - `CYCLE_ACTIVITY.*`
  - `EXE_ACTIVITY.*`
  - `INT_MISC.*`
  - `RS.EMPTY*`
  - `UOPS_EXECUTED.*`, `UOPS_ISSUED.*`, `UOPS_RETIRED.*`
- Some events require auxiliary MSR filters, e.g. `INT_MISC.UNKNOWN_BRANCH_CYCLES` and `UOPS_RETIRED.MS` via `MSRIndex: 0x3F7`.
- Topdown events are present both as denominator (`TOPDOWN.SLOTS`/`SLOTS_P`) and category numerators (`BACKEND_BOUND_SLOTS`, `BAD_SPEC_SLOTS`, `BR_MISPREDICT_SLOTS`, `MEMORY_BOUND_SLOTS`).

Dependencies:
- Depends on perf handling Intel PMU JSON fields beyond base encodings: PEBS precision metadata, fixed vs programmable counter distinctions, `CounterMask`, `Invert`, `EdgeDetect`, and MSR setup.
- Semantics depend on SMT-aware distribution rules described in the `PublicDescription` fields for several clock/topdown events.

Integration role:
- This is the central performance-analysis table for core execution on Granite Rapids.
- It enables both low-level counter collection and higher-level derived workflows such as IPC, branch-cost analysis, load/store pressure diagnosis, and Topdown Microarchitecture Analysis.

Risks:
- Some names are near-duplicates with different counting domains (`THREAD` vs `THREAD_P`, `REF_TSC` vs `REF_TSC_P`, `SLOTS` vs `SLOTS_P`); misuse will skew ratios.
- PEBS “cost” events fire on the instruction after the mispredicted branch, not the branch itself; consumers must interpret samples carefully.
- Counter constraints vary widely; several events are limited to counters `0-3` or even `0` only.
- `Invert`/`EdgeDetect` events are easy to misread because they count transitions or absence conditions, not raw occurrences.

Study notes:
- Read this file by families, not linearly: branches, clocks, stall/bound, Topdown, uop lifecycle.
- The JSON doubles as a microarchitecture glossary: many `PublicDescription` fields document intended ratio numerators/denominators and PEBS behavior.
