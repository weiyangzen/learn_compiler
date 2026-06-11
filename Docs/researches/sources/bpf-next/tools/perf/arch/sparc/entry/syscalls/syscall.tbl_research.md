# Research: sources/bpf-next/tools/perf/arch/sparc/entry/syscalls/syscall.tbl

Source group: `group-004436-a5756e85652b`
Grouped report: `Docs/researches/groups/group-004436-a5756e85652b_research.md`

## `sources/bpf-next/tools/perf/arch/sparc/entry/syscalls/syscall.tbl`
**Purpose:** SPARC syscall ABI table across `common`, `32`, and `64` entries. **Key symbols/config:** mixes classic SunOS/compat cases, SPARC-specific wrappers, and newer syscalls through `rseq_slice_yield`; comments track reserved or repurposed slots. **Dependencies/integration:** syscall-number/entrypoint source for build and ABI tooling. **Risks/study notes:** high compat complexity; note the interplay between 32-bit compat entrypoints and 64-bit native handlers.
