# Research: sources/bpf-next/arch/s390/include/asm/pai.h

Source group: `group-000865-d3b8050d756b`
Grouped report: `Docs/researches/groups/group-000865-d3b8050d756b_research.md`

## `sources/bpf-next/arch/s390/include/asm/pai.h`
Processor Activity Instrumentation support, mainly for crypto/NNPA counters. `qpaci()` queries counter capabilities via a raw instruction, static key `pai_key` gates runtime overhead, and `pai_kernel_enter()/exit()` toggle a kernel-offset bit in lowcore `ccd` only on user<->kernel transitions with perf enabled. Integration is with perf events, lowcore counter designation, and user-mode checks; risk is subtle correctness around nesting and ensuring only user-originated samples flip the kernel offset.
