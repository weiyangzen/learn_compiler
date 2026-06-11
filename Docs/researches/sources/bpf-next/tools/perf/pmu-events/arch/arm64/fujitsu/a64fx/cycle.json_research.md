# Research: sources/bpf-next/tools/perf/pmu-events/arch/arm64/fujitsu/a64fx/cycle.json

Source group: `group-004449-fbda0b8ee188`
Grouped report: `Docs/researches/groups/group-004449-fbda0b8ee188_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/fujitsu/a64fx/cycle.json`
This file exposes only `CPU_CYCLES` for A64FX. It depends entirely on the common arm64 event registry for code/description and serves as the normalization base for any A64FX metrics built elsewhere. Risk is trivial structurally, but study should remember it provides the timing denominator needed to interpret A64FX custom wait/energy events.
