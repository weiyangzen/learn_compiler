# Research: sources/bpf-next/tools/perf/arch/mips/entry/syscalls/syscall_n64.tbl

Source group: `group-004436-a5756e85652b`
Grouped report: `Docs/researches/groups/group-004436-a5756e85652b_research.md`

## `sources/bpf-next/tools/perf/arch/mips/entry/syscalls/syscall_n64.tbl`
**Purpose:** ABI source table for MIPS N64 syscall numbering and entrypoints. **Key symbols/config:** four-column format `<nr> <abi> <name> <entry>`; large ordered mapping from `read` through newer syscalls like `io_uring`, `landlock`, `mseal`, `listns`, `rseq_slice_yield`. **Dependencies/integration:** build-time syscall metadata and ABI documentation input. **Risks/study notes:** numbering stability is critical; reserved gaps and `sys_ni_syscall` placeholders matter; one late row uses `common` ABI despite the header comment saying this file is always `n64`, which is worth validating when studying generation rules.
