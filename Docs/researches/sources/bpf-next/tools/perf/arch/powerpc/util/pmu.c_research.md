# Research: sources/bpf-next/tools/perf/arch/powerpc/util/pmu.c

Source group: `group-004436-a5756e85652b`
Grouped report: `Docs/researches/groups/group-004436-a5756e85652b_research.md`

## `sources/bpf-next/tools/perf/arch/powerpc/util/pmu.c`
**Purpose:** PowerPC PMU arch initialization. **Key symbols/config:** `perf_pmu__arch_init()` attaches `perf_mem_events_power` when `pmu->is_core` is true. **Dependencies/integration:** plugs memory-event alias tables into core PMUs only. **Risks/study notes:** non-core PMUs get no PowerPC mem-event mapping from this file.
