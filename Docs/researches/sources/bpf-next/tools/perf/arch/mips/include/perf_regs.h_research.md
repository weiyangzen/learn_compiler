# Research: sources/bpf-next/tools/perf/arch/mips/include/perf_regs.h

Source group: `group-004436-a5756e85652b`
Grouped report: `Docs/researches/groups/group-004436-a5756e85652b_research.md`

## `sources/bpf-next/tools/perf/arch/mips/include/perf_regs.h`
**Purpose:** MIPS perf register ABI bridge. **Key symbols/config:** imports MIPS UAPI perf-reg definitions; sets `PERF_REGS_MAX` and `PERF_REGS_MASK`. **Dependencies/integration:** consumed by unwind and register-sampling code. **Risks/study notes:** no ABI-width macro is exposed here.
