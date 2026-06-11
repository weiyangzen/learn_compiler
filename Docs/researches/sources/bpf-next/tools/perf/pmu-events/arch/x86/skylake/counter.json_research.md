# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/skylake/counter.json

Source group: `group-004524-aa90c33155b9`
Grouped report: `Docs/researches/groups/group-004524-aa90c33155b9_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/skylake/counter.json`
- Purpose: declares available counter resources for Skylake PMU units.
- Important symbols/configuration: `Unit`, `CountersNumFixed`, and `CountersNumGeneric`. Visible units are `core` with `3` fixed and `4` generic counters, plus uncore-style units `CBOX`, `ARB`, and `cbox_0`.
- Dependencies: event files that name `Counter: "0,1,2,3"` implicitly depend on the `core` definition here. Any event targeting cbox/arb-style units depends on these resource counts matching the PMU unit selected elsewhere.
- Integration role: this file constrains scheduling/multiplexing of events. It explains why many events in adjacent files target only four generic counters and why fixed-counter architectural events are treated specially.
- Risks: mixed numeric/string encoding appears in the JSON (`"1"` vs `1`), which is harmless only if the consumer normalizes types. The presence of both `CBOX` and `cbox_0` suggests unit-name sensitivity matters.
- Study notes: use this file as the resource map before reasoning about event coexistence, especially when a metric needs multiple generic counters or fixed-counter assumptions.
