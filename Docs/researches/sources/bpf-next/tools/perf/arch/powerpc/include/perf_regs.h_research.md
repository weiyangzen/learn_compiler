# Research: sources/bpf-next/tools/perf/arch/powerpc/include/perf_regs.h

Source group: `group-004436-a5756e85652b`
Grouped report: `Docs/researches/groups/group-004436-a5756e85652b_research.md`

## `sources/bpf-next/tools/perf/arch/powerpc/include/perf_regs.h`
**Purpose:** PowerPC perf register ABI bridge plus test helper prototype. **Key symbols/config:** declares `perf_regs_load(u64 *regs)`; defines `PERF_REGS_MASK`, `PERF_REGS_MAX`, and `PERF_SAMPLE_REGS_ABI` chosen by `__powerpc64__`. **Dependencies/integration:** used heavily by unwind tests and libunwind integration. **Risks/study notes:** ABI width is compile-time, not runtime.
