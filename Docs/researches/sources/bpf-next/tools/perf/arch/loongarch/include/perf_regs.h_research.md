# Research: sources/bpf-next/tools/perf/arch/loongarch/include/perf_regs.h

Source group: `group-004436-a5756e85652b`
Grouped report: `Docs/researches/groups/group-004436-a5756e85652b_research.md`

## `sources/bpf-next/tools/perf/arch/loongarch/include/perf_regs.h`
**Purpose:** LoongArch perf register ABI bridge. **Key symbols/config:** imports UAPI enum; defines `PERF_REGS_MAX` and `PERF_REGS_MASK` from `PERF_REG_LOONGARCH_MAX`. **Dependencies/integration:** shared by unwinding and sample-register handling. **Risks/study notes:** unlike some other arches, no `PERF_SAMPLE_REGS_ABI` macro is defined here.
