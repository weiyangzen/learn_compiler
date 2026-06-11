# Research: sources/bpf-next/arch/riscv/kernel/entry.S

Source group: `group-000858-9abff3e8fb08`
Grouped report: `Docs/researches/groups/group-000858-9abff3e8fb08_research.md`

## `sources/bpf-next/arch/riscv/kernel/entry.S`
- Purpose: main trap/interrupt entry, context save/restore, exception dispatch, syscall return path, IRQ-stack switching, and integer context switch assembly.
- Important symbols: `handle_exception`, `ret_from_exception`, `__switch_to`, `call_on_irq_stack`, `excp_vect_table`, `new_vmalloc_check`, shadow-stack save/restore macros.
- Dependencies: CSR trap state, `thread_info`/`pt_regs` layouts, alternative patching, vector preemption hooks, shadow call stack, bad-stack handler, trap C functions.
- Integration role: central low-level entry path for almost every asynchronous control transfer on RISC-V Linux.
- Risks: extremely stateful. Correctness depends on CSR_SCRATCH conventions, stack-pointer bookkeeping, `new_vmalloc` retry logic, reservation clearing before return, and optional vector/shadow-stack features. Small ordering bugs here are catastrophic.
- Study notes: the `new_vmalloc_check` fast path can resolve kernel page faults by observing a per-CPU pending bit, optionally doing `sfence.vma`, and `sret`-retrying without full trap processing.
