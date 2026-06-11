# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/broadwellde/counter.json

Source group: `group-004467-c3a997a3cd64`
Grouped report: `Docs/researches/groups/group-004467-c3a997a3cd64_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/broadwellde/counter.json`
- Purpose: declares counter inventory per PMU unit for Broadwell-DE core and uncore blocks.
- Important fields: `Unit`, `CountersNumFixed`, `CountersNumGeneric`.
- Key symbols/configuration: core PMU exposes `3` fixed and `4` generic counters; uncore blocks (`CBOX`, `HA`, `IRP`, `PCU`, `R2PCIe`, `UBOX`, `iMC`) expose only generic counters with per-unit counts.
- Dependencies: constrains scheduling feasibility for raw events and derived metrics, especially formulas marked with no-group constraints or those mixing core and uncore sources.
- Integration role: likely informs perf’s multiplexing and grouping logic for this microarchitecture subset.
- Risks: low generic-counter counts make large metric groups expensive or impossible to schedule without multiplexing; mixed core/uncore formulas are especially sensitive.
