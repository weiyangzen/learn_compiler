# Research: sources/bpf-next/tools/perf/arch/s390/include/perf_regs.h

Source group: `group-004436-a5756e85652b`
Grouped report: `Docs/researches/groups/group-004436-a5756e85652b_research.md`

## `sources/bpf-next/tools/perf/arch/s390/include/perf_regs.h`
**Purpose:** s390 perf register ABI bridge plus register-load helper declaration. **Key symbols/config:** declares `perf_regs_load(u64 *regs)` and defines `PERF_REGS_MASK`, `PERF_REGS_MAX`, `PERF_SAMPLE_REGS_ABI_64`. **Dependencies/integration:** used by unwind tests and sample-register handling. **Risks/study notes:** no SPDX tag is present in this snippet, unlike neighboring files.
