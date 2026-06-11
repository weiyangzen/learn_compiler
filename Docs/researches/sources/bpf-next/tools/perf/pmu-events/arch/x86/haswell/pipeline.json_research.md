# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/haswell/pipeline.json

Source group: `group-004489-9d1fc6c87bd1`
Grouped report: `Docs/researches/groups/group-004489-9d1fc6c87bd1_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/haswell/pipeline.json`
Defines a large share of the core pipeline, branch, uop, recovery, resource-stall, machine-clear, and execution-port events used by Haswell metrics. This is one of the main raw-event backbones for top-down analysis.

Key event families include branch execution/retirement (`BR_INST_*`, `BR_MISP_*`), clock/reference events (`CPU_CLK_*`), cycle-activity stall events (`CYCLE_ACTIVITY.*`), retire/issue/execution counters (`INST_RETIRED.*`, `UOPS_ISSUED.*`, `UOPS_EXECUTED.*`, `UOPS_RETIRED.*`), front/back-pressure helpers like `RS_EVENTS.EMPTY_*`, `RESOURCE_STALLS.*`, `INT_MISC.RECOVERY_CYCLES*`, and port-dispatch events `UOPS_DISPATCHED_PORT.PORT_0..7`.

Dependencies are direct: many formulas in [hsw-metrics.json](/home/sansha/Github/learn_compiler/sources/bpf-next/tools/perf/pmu-events/arch/x86/haswell/hsw-metrics.json) reference these names verbatim. Several entries also encode PMU semantics through `AnyThread`, `CounterMask`, `Invert`, `EdgeDetect`, `PEBS`, and fixed-counter placement.

Risks are concentrated around subtle counting modes. The same base event often appears in thread/core, fixed/programmed, or cycle/occurrence variants; using the wrong one changes metric meaning materially. Several events also carry errata (`HSD30`, `HSD135`, `HSD144`, etc.). Study notes: map this file into subsystems first, then track which exact variants the metric formulas choose.
