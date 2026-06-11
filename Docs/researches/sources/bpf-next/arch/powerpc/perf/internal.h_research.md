# Research: sources/bpf-next/arch/powerpc/perf/internal.h

Source group: `group-000839-38258da2f174`
Grouped report: `Docs/researches/groups/group-000839-38258da2f174_research.md`

## `sources/bpf-next/arch/powerpc/perf/internal.h`
- Purpose: internal init prototypes for architecture-specific PMU registration.
- Important symbols/config: declarations for `init_power{5,5p,6,7,8,9,10,11}_pmu()`, `init_ppc970_pmu()`, `init_generic_compat_pmu()`.
- Dependencies: included by PMU-common code elsewhere in this subsystem.
- Integration role: provides the static init surface for CPU/PVR-specific PMU selection.
- Risks: none in this file; it is purely declarative.
- Study notes: useful as the index of supported PowerPC PMU backends in this directory.
