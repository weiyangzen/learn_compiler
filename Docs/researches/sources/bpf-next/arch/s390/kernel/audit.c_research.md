# Research: sources/bpf-next/arch/s390/kernel/audit.c

Source group: `group-000867-903049a48928`
Grouped report: `Docs/researches/groups/group-000867-903049a48928_research.md`

## `sources/bpf-next/arch/s390/kernel/audit.c`
- s390 audit classification glue: defines syscall classes from asm-generic include fragments, classifies special syscalls in `audit_classify_syscall()`, and registers the class tables at init.
- Dependencies are the generic audit headers and s390 syscall numbers; integration is purely audit subsystem metadata. `audit_classify_arch()` currently returns 0 unconditionally, so the interesting logic is syscall categorization, not arch-ID dispatch.
