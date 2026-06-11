# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/ivytown/pipeline.json

Source group: `group-004499-a1b4b6b93506`
Grouped report: `Docs/researches/groups/group-004499-a1b4b6b93506_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/ivytown/pipeline.json`

This file is a data table of Intel IvyTown core PMU events for `perf`. It does not contain executable logic; its job is to map stable symbolic event names such as `BR_INST_RETIRED.ALL_BRANCHES` or `UOPS_EXECUTED.THREAD` onto raw hardware encodings and qualifiers that perf can program into the PMU.

Important symbols/configuration:
- Core identity is encoded through per-entry fields like `EventName`, `EventCode`, `UMask`, and `Counter`.
- Qualifier fields refine the raw event: `CounterMask`, `EdgeDetect`, `Invert`, `AnyThread`, and `PEBS`.
- `SampleAfterValue` provides a default sampling period hint for sampling-oriented uses.
- Some events target fixed-function counters instead of programmable counters, e.g. `INST_RETIRED.ANY`, `CPU_CLK_UNHALTED.THREAD`, and `CPU_CLK_UNHALTED.REF_TSC`; those entries omit `EventCode` because the counter selection itself is the interface.
- The file covers several PMU domains: arithmetic (`ARITH.*`), branches and mispredicts (`BR_*`), clocks (`CPU_CLK_*`), stall/cycle accounting (`CYCLE_ACTIVITY.*`, `RESOURCE_STALLS.*`), frontend issues (`ILD_STALL.*`, `LSD.*`), machine clears, load blocking, and uop issue/execute/retire activity.

Dependencies and integration role:
- This depends on perf’s PMU-events JSON ingestion format and on IvyTown’s documented PMU encoding model.
- It integrates as architecture-specific event metadata under `tools/perf/pmu-events/arch/x86/ivytown/`, so higher-level perf tooling can expose human-readable event names instead of requiring raw `event=0x...,umask=0x...` syntax.
- The file is effectively part of a binary-tooling interface: incorrect values here translate directly into incorrect MSR programming and misleading measurements.

Risks and sharp edges:
- Several entries are aliases over the same raw encoding with different naming or explanatory emphasis, for example `CPU_CLK_THREAD_UNHALTED.REF_XCLK` and `CPU_CLK_UNHALTED.REF_XCLK`; consumers must treat names as semantic aliases, not assume unique encodings.
- Some distinctions rely entirely on qualifiers rather than different event codes, such as count-vs-cycles patterns using `CounterMask`, `Invert`, and `EdgeDetect`; misinterpreting those fields would invert the meaning of the metric.
- Speculative vs retired branch families (`BR_INST_EXEC.*` vs `BR_INST_RETIRED.*`, `BR_MISP_EXEC.*` vs `BR_MISP_RETIRED.*`) are easy to confuse and can lead to invalid comparisons.
- A few descriptions mention behavior not explicitly encoded in visible fields, e.g. `BR_INST_RETIRED.NEAR_CALL_R3` mentions ring 3 but shows the same visible encoding as `NEAR_CALL`; any privilege filtering is not represented in this file snippet.
- Counter availability varies by event (`Counter: "2"` for some `CYCLE_ACTIVITY` variants, fixed counters for architectural events), so tooling must honor placement constraints.

Study notes:
- Read entries as `(name, raw encoding, qualifiers, allowed counters)` tuples; that is the real schema.
- The most instructive clusters are `CYCLE_ACTIVITY.*`, `UOPS_EXECUTED.*`, `UOPS_ISSUED.*`, and `UOPS_RETIRED.*`, because they show how the same base event is specialized with `CounterMask`/`Invert` into throughput and stall metrics.
- Branch sections also show the naming strategy perf uses: broad umbrella events first, then narrower specializations sharing the same base event code with different `UMask` values.
