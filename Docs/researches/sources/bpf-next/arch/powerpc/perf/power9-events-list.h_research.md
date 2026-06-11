# Research: sources/bpf-next/arch/powerpc/perf/power9-events-list.h

Source group: `group-000840-92a27ab16c79`
Grouped report: `Docs/researches/groups/group-000840-92a27ab16c79_research.md`

## `sources/bpf-next/arch/powerpc/perf/power9-events-list.h`
Purpose: POWER9 event catalog for enum/sysfs generation, including generic/cache events, alternate encodings, blacklisted errata-sensitive events, and memory-load/store sampling events.
Key symbols/config: `PM_LD_MISS_L1_FIN` vs `PM_LD_MISS_L1`, run-state alternates, blacklisted event constants, and `MEM_LOADS`/`MEM_STORES` raw encodings embedding threshold/sampling bits.
Dependencies/integration: consumed by `power9-pmu.c` for enum creation and exported perf attributes.
Risks/study notes: unlike earlier lists, this one intentionally includes events later blocked by silicon revision logic; the distinction between finish-counted and alternate miss events matters for generic perf mappings.
