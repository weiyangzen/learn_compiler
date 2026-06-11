# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/elkhartlake/counter.json

Source group: `group-004478-6ffb7901ecdc`
Grouped report: `Docs/researches/groups/group-004478-6ffb7901ecdc_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/elkhartlake/counter.json`
- Purpose: declares PMU counter topology for Elkhart Lake core events.
- Important symbols/configuration: one `Unit` entry, `core`, with `CountersNumFixed: 3` and `CountersNumGeneric: 4`.
- Dependencies/integration: this is configuration metadata consumed alongside event files to validate which counters a tool may schedule events onto.
- Risks: any mismatch between this topology and event definitions would cause scheduling or multiplexing errors; fixed vs generic availability matters because some events in `pipeline.json` are explicitly fixed-counter aliases.
- Study notes: this file is intentionally small but important because it bounds the feasible concurrency of event collection for the entire Elkhart Lake directory.
