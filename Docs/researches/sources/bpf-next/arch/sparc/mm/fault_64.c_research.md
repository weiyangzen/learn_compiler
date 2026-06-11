# Research: sources/bpf-next/arch/sparc/mm/fault_64.c

Source group: `group-000895-46624281c99c`
Grouped report: `Docs/researches/groups/group-000895-46624281c99c_research.md`

## `sources/bpf-next/arch/sparc/mm/fault_64.c`
64-bit SPARC fault handler with substantial ISA-specific policy. It can probe user instructions via page tables (`get_user_insn()`), distinguish ITLB/DTLB/write/non-faulting-load cases, repair kernel faults through exception tables, synthesize precise signal addresses, grow stacks, and manage TSB growth thresholds after successful faults.

Dependencies span kprobes, context tracking, ASIs, hugepage/THP helpers, TLB miss fault-code bits, and MMU-specific helpers like `handle_ld_nf()`/`handle_ldf_stq()`. Study focus should be instruction decoding for ambiguous DTLB misses, kernel-vs-user fault split, and the interaction between fault handling and TSB sizing.
