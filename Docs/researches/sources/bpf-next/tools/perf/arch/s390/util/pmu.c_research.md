# Research: sources/bpf-next/tools/perf/arch/s390/util/pmu.c

Source group: `group-004436-a5756e85652b`
Grouped report: `Docs/researches/groups/group-004436-a5756e85652b_research.md`

## `sources/bpf-next/tools/perf/arch/s390/util/pmu.c`
**Purpose:** s390 PMU arch initialization. **Key symbols/config:** marks PMUs named `pai_crypto`, `pai_ext`, or `cpum_cf` as `selectable`. **Dependencies/integration:** plugs into generic `perf_pmu__arch_init()` flow. **Risks/study notes:** name-based policy means exact PMU naming matters.
