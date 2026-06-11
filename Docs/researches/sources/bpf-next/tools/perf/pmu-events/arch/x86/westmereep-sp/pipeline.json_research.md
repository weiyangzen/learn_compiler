# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/westmereep-sp/pipeline.json

Source group: `group-004533-63beb151277e`
Grouped report: `Docs/researches/groups/group-004533-63beb151277e_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/westmereep-sp/pipeline.json`
Visible payload matches the DP pipeline file and serves the same role: a comprehensive execution/branch/stall/uop catalog for core-level profiling. Important families are the same broad groups: `ARITH.*`, `BACLEAR*`, `BPU_*`, `BR_*`, `CPU_CLK_UNHALTED.*`, `ILD_STALL.*`, `INST_RETIRED.*`, `LSD.*`, `MACHINE_CLEARS.*`, `RAT_STALLS.*`, `RESOURCE_STALLS.*`, `SSEX_UOPS_RETIRED.*`, `UOPS_DECODED.*`, `UOPS_EXECUTED.*`, `UOPS_ISSUED.*`, and `UOPS_RETIRED.*`, with frequent use of `PEBS`, `AnyThread`, `CounterMask`, `Invert`, and `EdgeDetect`. Integration-wise it is the backbone for SP core analysis. Risk is high signal overlap between similarly named derived events, especially where invert logic turns a base event into a stall metric.
