# Research: sources/bpf-next/tools/perf/pmu-events/arch/powerpc/power10/pmc.json

Source group: `group-004452-9b061a9f9954`
Grouped report: `Docs/researches/groups/group-004452-9b061a9f9954_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/powerpc/power10/pmc.json`
- Purpose: base POWER10 PMC/core accounting catalog: cycle counters, completed/finished instructions, run-latch-qualified variants, privilege-state counters, threshold exceptions, and PMC bookkeeping events.
- Important symbols/config: the anchor events for derived metrics are `PM_CYC`, `PM_RUN_CYC`, `PM_INST_CMPL`, `PM_RUN_INST_CMPL`, and `PM_INST_FIN`. The file also exposes `PM_PMC*_OVERFLOW`, `*_REWIND`, `*_SAVED`, and threshold exception events.
- Dependencies: `metrics.json` uses these base counters as denominators and normalization factors. State-qualified counters (`PM_HYPERVISOR_*`, `PM_PRIVILEGED_*`, `PM_ULTRAVISOR_*`) support privilege-aware studies.
- Integration role: supplies the architectural baseline for IPC/CPI-style formulas and the low-level PMC state useful for tooling/debug of speculative counting.
- Risks: this file mixes end-user-meaningful workload counters with PMC-control internals, so not every symbol is appropriate for public metrics. Changing names here would ripple broadly because many formulas depend on them.
- Study notes: `PM_RUN_*` counters are especially important because many POWER10 metrics normalize to run-latch-active time rather than wall cycles.
