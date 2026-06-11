# Research: sources/bpf-next/arch/powerpc/perf/power5-pmu.c

Source group: `group-000839-38258da2f174`
Grouped report: `Docs/researches/groups/group-000839-38258da2f174_research.md`

## `sources/bpf-next/arch/powerpc/perf/power5-pmu.c`
- Purpose: PMU backend for original POWER5 processors.
- Important symbols/config: similar structure to POWER5+ but with different constraint layout, PMC group balancing (`PMC1/2` vs `PMC3/4`), marked-instruction detection, and `power5_compute_mmcr()`.
- Dependencies: uses the same `power_pmu` integration model and POWER5-specific MMCR/MMCRA semantics.
- Integration role: validates POWER5 raw event encodings, resolves event-bus and PMC-group constraints, computes MMCR state, and exports generic/cache mappings.
- Risks: grouped PMC1/2 vs PMC3/4 constraints are stricter than later chips; marked-event detection relies on hard-coded decode tables and byte-lane masks.
- Study notes: best read against `power5+-pmu.c`; the structure is parallel, but the constraint model and some alternatives differ materially.
