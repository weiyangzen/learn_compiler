# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/westmereep-dp/pipeline.json

Source group: `group-004533-63beb151277e`
Grouped report: `Docs/researches/groups/group-004533-63beb151277e_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/westmereep-dp/pipeline.json`
This is the broad core-execution catalog: arithmetic (`ARITH.*`), branch decode/execute/retire/mispredict (`BR_*`), clocks (`CPU_CLK_UNHALTED.*`), frontend stalls (`ILD_STALL.*`), retirement (`INST_RETIRED.*`, `UOPS_RETIRED.*`), loop-stream detector (`LSD.*`), machine clears, RAT/resource stalls, SSE retired uops, decode/uop issue/execute families, and per-port execution views. Important configuration knobs include `PEBS`, `AnyThread`, `CounterMask`, `Invert`, `EdgeDetect`, and fixed-counter aliases, making this the main integration file for generic core performance analysis. Risk is semantic density: many aliases reuse one base event with different masks or invert logic, so it is easy to misread derived “stall cycles” and “total cycles” events or mix thread-local with core-wide `AnyThread=1` signals. Study it by family boundaries: decode, issue, execute, retire, then branch and stall causes.
