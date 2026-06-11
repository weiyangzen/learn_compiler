# Research: sources/bpf-next/arch/sparc/kernel/kstack.h

Source group: `group-000889-2b494475b17c`
Grouped report: `Docs/researches/groups/group-000889-2b494475b17c_research.md`

## `sources/bpf-next/arch/sparc/kernel/kstack.h`
Purpose: inline helpers for validating SPARC kernel stack pointers, trap frames, and switching to the hardirq stack. Key symbols are `kstack_valid()`, `kstack_is_trap_frame()`, `set_hardirq_stack()`, and `restore_hardirq_stack()`. Dependencies are `thread_info`, per-CPU `hardirq_stack[]`/`softirq_stack[]`, `THREAD_SIZE`, `struct sparc_stackf`, `PT_REGS_MAGIC`, and raw `%sp` moves via inline asm. Integration role: shared safety utility for NMI/interrupt/trap code that must reason about alternate stacks and validate frames before unwinding or inspection. Risk/study note: callers must pass SP already adjusted for `STACK_BIAS`; trap-frame validation relies on the encoded `magic` mask, not just address range.
