# Research: sources/bpf-next/tools/perf/arch/powerpc/entry/syscalls/syscall.tbl

Source group: `group-004436-a5756e85652b`
Grouped report: `Docs/researches/groups/group-004436-a5756e85652b_research.md`

## `sources/bpf-next/tools/perf/arch/powerpc/entry/syscalls/syscall.tbl`
**Purpose:** PowerPC syscall ABI table across `common`, `nospu`, `spu`, `32`, and `64` variants. **Key symbols/config:** extensive per-ABI dispatch, many compat entrypoints, late modern syscalls through `rseq_slice_yield`; includes PowerPC-specific wrappers such as `sys_ppc_*`, `sys_switch_endian`, `sys_rtas`. **Dependencies/integration:** build-time syscall metadata and ABI source. **Risks/study notes:** ABI diversity is the core complexity; consumers must preserve reserved slots and per-ABI meaning, especially around legacy 32-bit and SPU cases.
