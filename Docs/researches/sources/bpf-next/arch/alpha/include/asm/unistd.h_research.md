# Research: sources/bpf-next/arch/alpha/include/asm/unistd.h

Source group: `group-000676-2331da7669bb`
Grouped report: `Docs/researches/groups/group-000676-2331da7669bb_research.md`

## `sources/bpf-next/arch/alpha/include/asm/unistd.h`
Purpose: exports syscall count and arch “want” selections for generic syscall code. Key symbols: `NR_syscalls`, `__ARCH_WANT_*`. Depends on uapi syscall numbers. Role: tells generic kernel which legacy syscall entry points Alpha still supports. Risks/study: mostly build-time feature selection.
