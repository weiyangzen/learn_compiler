# Research: sources/bpf-next/arch/powerpc/include/asm/thread_info.h

Source group: `group-000817-97be437de666`
Grouped report: `Docs/researches/groups/group-000817-97be437de666_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/thread_info.h`
Purpose: defines low-level per-thread state sizing/alignment and `struct thread_info`, plus TIF/TLF flag numbers and helper predicates. Dependencies/integration: stack geometry depends on `CONFIG_KASAN`, `CONFIG_VMAP_STACK`, `CONFIG_SMP`, compat mode, and PPC32/PPC64 accounting/livepatch options; risk/study note: flag numbering is ABI-to-assembly sensitive, `arch_within_stack_frames()` walks PPC frame chains for stack-object validation, and `clear_tsk_compat_task(tsk)` visibly references `p` instead of `tsk`, which is worth verifying in wider context.
