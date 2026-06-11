# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/icelakex/pipeline.json

Source group: `group-004496-34f572d85823`
Grouped report: `Docs/researches/groups/group-004496-34f572d85823_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/icelakex/pipeline.json`
Purpose: declarative PMU event catalog for Intel Ice Lake Xeon (`icelakex`) used by `perf`’s PMU-events machinery. It maps human-facing event names to raw architectural/model-specific encodings and sampling defaults so tooling can expose stable aliases like `BR_MISP_RETIRED.COND` or `TOPDOWN.SLOTS` without hardcoding them in C.

Important symbols/configuration: each JSON object is one event definition. Core fields are `EventName`, `EventCode`, `UMask`, and `Counter`; optional qualifiers such as `CounterMask`, `EdgeDetect`, and `Invert` refine the raw programming model. `PublicDescription` and `BriefDescription` supply perf help text, while `SampleAfterValue` gives default sampling periods. The file mixes fixed-counter events (`INST_RETIRED.ANY`, `CPU_CLK_UNHALTED.THREAD`, `TOPDOWN.SLOTS`) with programmable-counter events, plus topdown/TMA events, branch retire/mispredict events, cycle activity stalls, uop dispatch/issue/retire metrics, LSD/decode signals, and machine-clear / assist diagnostics.

Dependencies: structurally depends on whatever perf-side parser expects this schema and field spelling; semantically depends on Ice Lake Xeon PMU encodings matching the listed `EventCode`/`UMask` combinations and fixed-counter assignments. It also assumes consumers understand architectural versus model-specific events and special behaviors like PEBS/non-PEBS distinctions described in text.

Integration role: this file is part of the arch-specific event database under `tools/perf/pmu-events`; perf likely ingests it during build or runtime table generation to populate `perf list`, event aliases, and derived analysis workflows. Events like `TOPDOWN.SLOTS`, `TOPDOWN.BACKEND_BOUND_SLOTS`, and `CPU_CLK_UNHALTED.*` are especially important as denominators or building blocks for higher-level performance analysis.

Risks: correctness is entirely data-driven, so small encoding mistakes silently produce misleading measurements. There are visible consistency hazards: mixed hex casing (`0x3C` vs `0x3c`), some entries missing `PublicDescription`, alias-style duplication (`ILD_STALL.LCP` described as alias to `DECODE.LCP`), and several special semantic caveats embedded only in prose rather than machine-readable flags. Fixed-counter events and distributed-per-thread/core semantics are easy to misuse if downstream code or users ignore the descriptions.

Study notes: read this as a schema-backed lookup table, not executable logic. Group events by function when studying: branch behavior (`BR_*`), clocks (`CPU_CLK_UNHALTED.*`), stall attribution (`CYCLE_ACTIVITY.*`, `RESOURCE_STALLS.*`, `RS_EVENTS.*`), front-end delivery (`INST_DECODED.*`, `LSD.*`), back-end/uop flow (`UOPS_*`, `EXE_ACTIVITY.*`), and topdown analysis (`TOPDOWN.*`). Pay attention to qualifiers like `CounterMask` + `Invert` + `EdgeDetect`; those materially change meaning from simple event counts to thresholded cycle counts, edge-triggered occurrences, or “stall cycles” derived from inverted predicates.
