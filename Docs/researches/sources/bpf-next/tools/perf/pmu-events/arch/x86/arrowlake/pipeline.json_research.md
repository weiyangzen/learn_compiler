# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/arrowlake/pipeline.json

Source group: `group-004464-1d8a932a7c04`
Grouped report: `Docs/researches/groups/group-004464-1d8a932a7c04_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/arrowlake/pipeline.json`
- Purpose: primary Arrow Lake core PMU catalog for pipeline, branch, clock, uop, stall, Topdown, divider, load-block, machine-clear, and retirement events.
- Important symbols/configuration: dense use of `EventName`, `EventCode`, `UMask`, `Counter`, `CounterMask`, `EdgeDetect`, `Invert`, `MSRIndex/MSRValue`, `Errata`, `Deprecated`, and `Unit`. The same logical event often appears three times for `cpu_core`, `cpu_atom`, and `cpu_lowpower`, sometimes with different encodings or counter availability.
- Dependencies: consumed by perf’s pmu-events loader; hybrid PMU selection depends on `Unit`. Topdown events depend on fixed/general slot counters such as `TOPDOWN.SLOTS`, `TOPDOWN.SLOTS_P`, and matching numerator events. Some events require auxiliary hardware state, e.g. `MISC_RETIRED.LBR_INSERTS` needs LBR enablement, and several `INT_MISC`/`UOPS_RETIRED.MS*` entries program `MSR 0x3F7`.
- Integration role: supplies the event aliases perf exposes for Arrow Lake pipeline analysis, including architectural events (`INST_RETIRED.*`, `CPU_CLK_UNHALTED.*`) and model-specific metrics families (`TOPDOWN_*`, `EXE_ACTIVITY.*`, `BR_MISP_RETIRED.*`).
- Risks: high risk of misunderstanding because identical names map to different encodings by unit; deprecated aliases remain present; errata-tagged low-power events must not be treated as interchangeable with core/atom variants; fixed-counter aliases and programmable-counter aliases coexist under similar names.
- Study notes: read this as three overlapping PMU namespaces. The most structurally important families are `BR_*`, `CPU_CLK_UNHALTED.*`, `INST_RETIRED.*`, `TOPDOWN*`, `UOPS_*`, `LD_BLOCKS.*`, and `MACHINE_CLEARS.*`. Cost-suffixed branch-mispredict events on `cpu_core` are clearly intended for PEBS-style latency analysis even when precision is only described in text.
