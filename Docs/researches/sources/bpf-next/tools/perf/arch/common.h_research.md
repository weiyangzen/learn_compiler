# Research: sources/bpf-next/tools/perf/arch/common.h

Source group: `group-004436-a5756e85652b`
Grouped report: `Docs/researches/groups/group-004436-a5756e85652b_research.md`

## `sources/bpf-next/tools/perf/arch/common.h`
**Purpose:** Public declarations for the common arch helpers. **Key symbols/config:** forward-declares `struct perf_env`, exports `perf_env__lookup_objdump()` and `perf_env__single_address_space()`. **Dependencies/integration:** thin interface consumed by arch-aware perf code. **Risks/study notes:** no extra policy here; behavior lives entirely in `common.c`.
