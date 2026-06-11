# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/cascadelakex/counter.json

Source group: `group-004474-c573a2200c41`
Grouped report: `Docs/researches/groups/group-004474-c573a2200c41_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/cascadelakex/counter.json`

- Purpose: declares per-PMU-unit counter capacity for Cascade Lake Xeon.
- Important symbols/configuration: each object names a `Unit` and exposes `CountersNumFixed` plus `CountersNumGeneric`. Units listed here are `core`, `CHA`, `IIO`, `IRP`, `UPI`, `M2M`, `iMC`, `M3UPI`, `PCU`, and `UBOX`.
- Dependencies: this data is consumed by perf’s event scheduling/grouping logic so it knows how many events can be collected simultaneously on each PMU domain.
- Integration role: it is the hardware-resource constraint companion to the event/metric JSON files. The rest of the CLX event catalog can only be scheduled correctly if these per-unit limits are accurate.
- Risks: wrong counts would cause invalid grouping assumptions, failed event sets, or misleading multiplexed results. Uncore-heavy metrics in `clx-metrics.json` are especially sensitive because several units only expose 2-4 generic counters.
- Study notes: `core` has `3` fixed and `4` generic counters; most uncore units have no fixed counters. `iMC` and `UBOX` are the only listed uncore units with a fixed counter.
