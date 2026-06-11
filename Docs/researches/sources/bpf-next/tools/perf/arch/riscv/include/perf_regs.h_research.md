# Research: sources/bpf-next/tools/perf/arch/riscv/include/perf_regs.h

Source group: `group-004436-a5756e85652b`
Grouped report: `Docs/researches/groups/group-004436-a5756e85652b_research.md`

## `sources/bpf-next/tools/perf/arch/riscv/include/perf_regs.h`
**Purpose:** RISC-V perf register ABI bridge. **Key symbols/config:** imports UAPI perf register enum; defines `PERF_REGS_MASK`, `PERF_REGS_MAX`, and `PERF_SAMPLE_REGS_ABI` from `__riscv_xlen` when available, else `PERF_SAMPLE_REGS_NONE`. **Dependencies/integration:** shared by unwind/sample code. **Risks/study notes:** compile-time ABI detection means cross-build environments must define `__riscv_xlen` correctly.
