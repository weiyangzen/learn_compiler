# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/haswell/counter.json

Source group: `group-004488-e2e8bdb0b80a`
Grouped report: `Docs/researches/groups/group-004488-e2e8bdb0b80a_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/haswell/counter.json`
- Purpose: counter-capacity metadata for Haswell PMU units rather than event definitions.
- Important schema/symbols: each object names a `Unit` and declares `CountersNumFixed` and `CountersNumGeneric`; visible units are `core`, `CBOX`, `ARB`, and `cbox_0`.
- Dependencies/integration role: this informs perf about counter availability per PMU unit so event scheduling/validation can respect unit-specific hardware limits.
- Risks: numeric typing is inconsistent (`"3"` strings vs bare `1` integer); unit naming mixes generic families and one concrete instance (`cbox_0`), so consumers must not assume uniform naming conventions.
- Study notes: `core` exposes `3` fixed and `4` generic counters, while the listed uncore units are much smaller; `cbox_0` appears to model a special fixed-counter capability separately from generic `CBOX`.
