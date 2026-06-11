# Research: sources/bpf-next/tools/perf/arch/powerpc/util/evsel.c

Source group: `group-004436-a5756e85652b`
Grouped report: `Docs/researches/groups/group-004436-a5756e85652b_research.md`

## `sources/bpf-next/tools/perf/arch/powerpc/util/evsel.c`
**Purpose:** PowerPC-specific sampling-weight policy. **Key symbols/config:** `arch_evsel__set_sample_weight()` sets `WEIGHT_STRUCT` via `evsel__set_sample_bit()`. **Dependencies/integration:** arch hook into evsel setup. **Risks/study notes:** behavior is intentionally tiny but changes sample payload shape.
