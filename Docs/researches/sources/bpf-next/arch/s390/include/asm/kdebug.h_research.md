# Research: sources/bpf-next/arch/s390/include/asm/kdebug.h

Source group: `group-000865-d3b8050d756b`
Grouped report: `Docs/researches/groups/group-000865-d3b8050d756b_research.md`

## `sources/bpf-next/arch/s390/include/asm/kdebug.h`
Small crash/debug ABI header. It defines `enum die_val` reasons and declares the non-returning `die(struct pt_regs *, const char *)`. Integration is generic kernel die/oops handling; no inline behavior beyond the reason code set.
