# Research: sources/bpf-next/tools/perf/arch/x86/entry/syscalls/syscall_32.tbl

Source group: `group-004436-a5756e85652b`
Grouped report: `Docs/researches/groups/group-004436-a5756e85652b_research.md`

## `sources/bpf-next/tools/perf/arch/x86/entry/syscalls/syscall_32.tbl`
**Purpose:** i386 syscall ABI table. **Key symbols/config:** five-column format with optional compat entrypoint and `noreturn`; spans classic i386 syscalls, compat wrappers, and modern additions through `rseq_slice_yield`. **Dependencies/integration:** build-time source of 32-bit syscall numbers/stubs. **Risks/study notes:** table encodes many legacy oddities (`break`, `stty`, `gtty`, obsolete holes) that consumers must preserve for ABI stability.
