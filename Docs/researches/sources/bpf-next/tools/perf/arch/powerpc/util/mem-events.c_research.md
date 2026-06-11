# Research: sources/bpf-next/tools/perf/arch/powerpc/util/mem-events.c

Source group: `group-004436-a5756e85652b`
Grouped report: `Docs/researches/groups/group-004436-a5756e85652b_research.md`

## `sources/bpf-next/tools/perf/arch/powerpc/util/mem-events.c`
**Purpose:** Defines PowerPC memory-event aliases exposed through perf’s generic memory-event framework. **Key symbols/config:** `perf_mem_events_power[]` contains load/store templates for `"mem-loads"` and `"mem-stores"` using `%s/.../` formatting. **Dependencies/integration:** assigned into PMUs by `perf_pmu__arch_init()`. **Risks/study notes:** only two events are declared here; `ldlat` is false for both.
