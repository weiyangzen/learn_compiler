# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/meteorlake/uncore-other.json

Source group: `group-004511-8a197fe4d08f`
Grouped report: `Docs/researches/groups/group-004511-8a197fe4d08f_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/meteorlake/uncore-other.json`
Purpose: single fixed uncore socket clock definition.

Important symbols/configuration: `UNC_CLOCK.SOCKET` uses `Counter: "FIXED"`, `EventCode: "0xff"`, `PerPkg: "1"`, and `Unit: "CNCU"`. Description says it is a 48-bit fixed UCLK cycle counter.

Dependencies/integration role: likely denominator/reference timing source for package-level uncore measurements.

Risks: only one event exists, so consumers must not assume a fuller `CNCU` event set from this file. Fixed-counter semantics differ from programmable PMUs.

Study notes: this is a reference counter, not a workload classifier; pair it with other uncore events for rates.
