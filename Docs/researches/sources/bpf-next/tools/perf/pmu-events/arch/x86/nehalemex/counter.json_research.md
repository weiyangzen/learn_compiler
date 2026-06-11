# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/nehalemex/counter.json

Source group: `group-004512-1ab143f3481b`
Grouped report: `Docs/researches/groups/group-004512-1ab143f3481b_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/nehalemex/counter.json`
A minimal capability descriptor for Nehalem EX counters. It declares a single `core` unit with `CountersNumFixed: "4"` and `CountersNumGeneric: "4"`.

Its important symbols are just the numeric capacity fields and `Unit`. This file is configuration rather than event catalog data.

Integration role: it supplies the counter inventory that contextualizes the per-event `Counter` constraints used elsewhere in the Nehalem EX directory. Risk is low, but a wrong fixed/generic count would invalidate scheduling assumptions for many events. Study note: keep it in mind when reading files that pin events to fixed counters or specific programmable counters like `2` and `3`.
