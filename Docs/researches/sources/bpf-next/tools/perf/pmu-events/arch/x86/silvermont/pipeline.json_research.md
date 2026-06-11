# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/silvermont/pipeline.json

Source group: `group-004523-5e433b72b87d`
Grouped report: `Docs/researches/groups/group-004523-5e433b72b87d_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/silvermont/pipeline.json`
- Purpose: main Silvermont pipeline/retirement/control-flow event set, spanning retired branches, mispredictions, clocks, machine clears, allocation stalls, RS pressure, and retired uops.
- Important symbols/configuration: branch families `BR_INST_RETIRED.*` and `BR_MISP_RETIRED.*`; fixed/programmed clock and instruction events (`CPU_CLK_UNHALTED.*`, `INST_RETIRED.*`); pipeline disruption events (`MACHINE_CLEARS.*`, `NO_ALLOC_CYCLES.*`, `RS_FULL_STALL.*`); `UOPS_RETIRED.*`. Several events are PEBS-capable, and fixed-counter aliases explicitly name fixed counters 1-3.
- Dependencies: depends on both generic programmable counters and fixed counters declared in `counter.json`; PEBS handling is required for events carrying `PEBS`.
- Integration role: this file anchors most top-level performance analysis on Silvermont, supplying denominators and broad pipeline symptom events used in metric formulas.
- Risks: some public descriptions are truncated or duplicated, especially in `NO_ALLOC_CYCLES.MISPREDICTS` and fixed-clock text; PEBS field values vary (`1`, `2`) and must match perf’s expectations. Because this file mixes architected and model-specific events, portability assumptions are risky.
- Study notes: fixed-counter aliases are convenience names, while `*_P` variants are programmable equivalents; `NO_ALLOC_CYCLES.NOT_DELIVERED` is the front-end starvation signal, and `RS_FULL_STALL.*` captures back-end allocation blockage.
