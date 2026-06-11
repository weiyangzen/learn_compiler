# Research: sources/bpf-next/tools/perf/arch/x86/include/perf_regs.h

Source group: `group-004436-a5756e85652b`
Grouped report: `Docs/researches/groups/group-004436-a5756e85652b_research.md`

## `sources/bpf-next/tools/perf/arch/x86/include/perf_regs.h`
**Purpose:** x86 perf register ABI bridge plus register-load helper declaration. **Key symbols/config:** declares `perf_regs_load(u64 *regs)`; `PERF_REGS_MAX` is `PERF_REG_X86_XMM_MAX`; 32-bit builds use `PERF_REG_X86_32_MAX`, 64-bit builds mask out `DS/ES/FS/GS` via `REG_NOSUPPORT` and use `PERF_SAMPLE_REGS_ABI_64`. **Dependencies/integration:** shared by unwind tests and sample-register code. **Risks/study notes:** max register index includes XMM, but the 64-bit sample mask only covers through `PERF_REG_X86_64_MAX`, so SIMD regs are not sampled by this mask.
