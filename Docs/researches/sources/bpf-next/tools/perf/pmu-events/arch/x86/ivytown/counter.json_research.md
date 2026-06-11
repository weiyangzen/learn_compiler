# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/ivytown/counter.json

Source group: `group-004498-5d7a2848e70c`
Grouped report: `Docs/researches/groups/group-004498-5d7a2848e70c_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/ivytown/counter.json`
- Purpose: declares PMU counter inventory per Ivytown unit.
- Important symbols/configuration: each object names a `Unit` and the number of `CountersNumFixed` and `CountersNumGeneric`; core has `3` fixed and `4` generic, while uncore units vary (`CBOX`, `HA`, `iMC`, `IRP`, `PCU`, `QPI`, `R2PCIe`, `R3QPI`, `UBOX`).
- Dependencies: event schedulers, validation logic, and tooling that decides multiplexing feasibility depend on these capacities.
- Integration role: this file constrains how many events per PMU unit can be collected concurrently and explains why some units must multiplex earlier than others.
- Risks: formulas or event groups that assume homogeneous counter availability across units will overcommit scarce units like `IRP` or `UBOX`.
- Study notes: this is infrastructure metadata rather than semantic PMU data, but it is critical for understanding grouping and multiplexing behavior.
