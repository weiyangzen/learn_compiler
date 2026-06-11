# Research: sources/bpf-next/tools/perf/pmu-events/arch/powerpc/power8/pipeline.json

Source group: `group-004453-574b84ab7389`
Grouped report: `Docs/researches/groups/group-004453-574b84ab7389_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/powerpc/power8/pipeline.json`
- Purpose: compact raw-event table for core pipeline and execution-flow counters. This file holds the baseline counters that most higher-level formulas divide by or decompose.
- Important symbols/configuration: key events include `PM_CYC`, `PM_RUN_CYC`, `PM_RUN_INST_CMPL`, `PM_1PLUS_PPC_CMPL`, `PM_1PLUS_PPC_DISP`, `PM_CMPLU_STALL` and its stall subclasses, dispatch-hold events, flush events, SMT-mode run-cycle counters, LSU reject/store/load counters, and transaction/tablewalk timing counters.
- Dependencies: `metrics.json` depends heavily on this file for CPI, IPC, stall, utilization, and mode-percentage formulas. It also complements `other.json`, which supplies branch/cache/marked-source detail not present here.
- Integration role: foundation layer for Power8 perf calculations. If `other.json` provides fine-grained causes, `pipeline.json` provides the baseline totals and control-flow counters needed to normalize them.
- Risks: several names differ only by subtle scope or phase, so misuse is easy: `PM_CYC` vs `PM_RUN_CYC`, `PM_ST_FIN` vs `PM_ST_CMPL`, `PM_LSU_FIN` vs `PM_RUN_INST_CMPL`, and `PM_CMPLU_STALL` vs specific stall subclasses. Public descriptions also expose hardware caveats such as `PM_1PLUS_PPC_DISP` mentioning `HW016521`.
- Study notes: map this file into three buckets: denominators (`RUN_*`, `CYC`, instruction/group totals), stall/flush state (`PM_CMPLU_STALL_*`, `PM_FLUSH*`, dispatch holds), and mode/scope counters (`SMT*`, HV, TM). That structure explains most formulas in `metrics.json`.
