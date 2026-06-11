# Research: sources/bpf-next/tools/perf/arch/x86/entry/syscalls/syscall_64.tbl

Source group: `group-004436-a5756e85652b`
Grouped report: `Docs/researches/groups/group-004436-a5756e85652b_research.md`

## `sources/bpf-next/tools/perf/arch/x86/entry/syscalls/syscall_64.tbl`
**Purpose:** x86_64 and x32 syscall ABI table. **Key symbols/config:** `common/64/x32` ABI columns; native syscall numbering through `rseq_slice_yield`; explicit note that numbers `512-547` are the legacy x32-special range, with new calls added after the last common entry. **Dependencies/integration:** build-time source for 64-bit/x32 syscall stubs and metadata. **Risks/study notes:** x32 numbering is the key special case; comments are part of the contract because they explain why later numbering avoids `387-423` and `512-547`.
