# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/skylakex/counter.json

Source group: `group-004525-9f3e5907d646`
Grouped report: `Docs/researches/groups/group-004525-9f3e5907d646_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/skylakex/counter.json`
- Purpose: declares counter inventory per PMU unit for Skylake-X, not event semantics.
- Important fields: `Unit`, `CountersNumFixed`, `CountersNumGeneric`.
- Key symbols/configuration: `core` has `3` fixed and `4` generic counters; uncore blocks such as `CHA`, `IIO`, `UPI`, `M2M`, `PCU` mostly have only generic counters; `iMC` and `UBOX` expose a single fixed counter; `IRP` is notably narrow with only `2` generics.
- Dependencies: event grouping/scheduling logic must consult this table to decide whether a requested set is directly countable or requires multiplexing.
- Integration role: this is capacity metadata for the rest of the PMU JSON inventory. It matters for `perf stat` correctness, constraint solving, and user expectations around simultaneous collection.
- Risks: small generic-counter counts on several units make broad event groups expensive or inaccurate under multiplexing. Unit names must match the PMU unit names used by the corresponding event files.
- Study notes: keep this file beside the raw event tables when reasoning about feasibility. Many “why can’t I count these together?” questions reduce to this inventory.
