# Research: sources/bpf-next/tools/perf/arch/arm/util/pmu.c

Source group: `group-004435-075b4c149a16`
Grouped report: `Docs/researches/groups/group-004435-075b4c149a16_research.md`

## `sources/bpf-next/tools/perf/arch/arm/util/pmu.c`
- Purpose: ARM perf PMU arch-specific initialization.
- Important symbols: `perf_pmu__arch_init()`.
- Dependencies: CoreSight/ARM SPE/HiSi PTT names, PMU and CPU-map utilities, arm64 mem-events header for SPE.
- Integration role: tags PMUs as selectable auxtrace-capable and fixes broken PMU CPU maps by intersecting with online CPUs.
- Risks/study notes: on `__aarch64__`, ARM-side file also configures SPE/PTT, so this source is shared across arm/arm64 build contexts.
