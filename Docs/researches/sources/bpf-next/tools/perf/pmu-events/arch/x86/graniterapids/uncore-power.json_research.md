# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/graniterapids/uncore-power.json

Source group: `group-004488-e2e8bdb0b80a`
Grouped report: `Docs/researches/groups/group-004488-e2e8bdb0b80a_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/graniterapids/uncore-power.json`
- Purpose: Granite Rapids power-control-unit (`PCU`) PMU definitions for package-level clock, thermal/power frequency limiting, frequency-transition time, package C-state residency, core C-state occupancy, and PROCHOT activity.
- Important schema/symbols: all events are package-wide (`PerPkg: "1"`, `Unit: "PCU"`); most are cycle/residency style counters without `UMask`; `UNC_P_CLOCKTICKS` is the timing baseline.
- Notable content groups: strongest-limit cycle counters (`THERMAL`, `POWER`), transition cycles, package residency in `C2E`/`C6`, occupancy of cores in `C0/C3/C6`, and internal/external PROCHOT cycle counters.
- Dependencies/integration role: this file acts as the perf event-name database for the PCU block on Granite Rapids, enabling system-level power and idle-state profiling.
- Risks: descriptions explicitly mix “cycles” and “count entrances with edge detect” guidance, so raw totals are easy to misinterpret; most interesting events are marked `Experimental`; per-package scope means these are unsuitable for thread- or core-local attribution.
- Study notes: `CLOCKTICKS` is the natural denominator for residency ratios; occupancy events represent average cores in state over time, not event counts; package C-state residency excludes transition time per the descriptions.
