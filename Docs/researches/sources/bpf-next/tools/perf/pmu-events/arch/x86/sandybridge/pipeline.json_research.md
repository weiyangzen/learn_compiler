# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/sandybridge/pipeline.json

Source group: `group-004516-945d6b1e72ab`
Grouped report: `Docs/researches/groups/group-004516-945d6b1e72ab_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/sandybridge/pipeline.json`
- Purpose: main core-pipeline catalog for execution, branches, cycles, issue/dispatch/retire, stalls, LSD, machine clears, load blocking, and resource contention.
- Important symbols/config: architectural anchors include `INST_RETIRED.ANY`, `CPU_CLK_UNHALTED.*`, `UOPS_ISSUED.ANY`, `UOPS_RETIRED.RETIRE_SLOTS`; branch families split speculative execution (`BR_INST_EXEC.*`, `BR_MISP_EXEC.*`) from retired/PEBS (`BR_INST_RETIRED.*`, `BR_MISP_RETIRED.*`).
- Dependencies/integration: this is the backbone for many top-down formulas in `snb-metrics.json`; fixed counters and `AnyThread` variants matter for SMT-aware expressions like `tma_info_core_core_clks`.
- Risks/study notes: some event names are aliases around the same raw event with different qualifiers, and several formulas depend on exact domain assumptions (`thread` vs `core`, speculative vs retired). Study by subsystem: clocks/retire, branch prediction, memory blocking, resource stalls, then uop flow.
