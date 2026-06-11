# Research: sources/bpf-next/arch/powerpc/perf/ppc970-pmu.c

Source group: `group-000840-92a27ab16c79`
Grouped report: `Docs/researches/groups/group-000840-92a27ab16c79_research.md`

## `sources/bpf-next/arch/powerpc/perf/ppc970-pmu.c`
Purpose: PMU backend for PPC970-family CPUs with 8 counters, older MMCR layout, mixed direct/bus/decode/add events, and generic/cache mappings.
Key symbols/config: PPC970 event/MMCR bitfield macros, `direct_marked_event[]`, `unit_cons[][]`, `p970_get_constraint()`, `p970_compute_mmcr()`, `ppc970_pmu`.
Dependencies/integration: uses `internal.h` PMU framework, older 970-specific MMCR0/MMCR1 programming, and generic perf hardware/cache tables.
Risks/study notes: resource assignment is more complex than newer chips because PMC groups, TTM muxes, byte lanes, and SPCSEL all interact; direct event disable uses `PMCxSEL=0x08`, and marked-instruction detection spans both direct and bus events.
