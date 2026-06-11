# Research: sources/bpf-next/arch/s390/include/asm/mmu_context.h

Source group: `group-000865-d3b8050d756b`
Grouped report: `Docs/researches/groups/group-000865-d3b8050d756b_research.md`

## `sources/bpf-next/arch/s390/include/asm/mmu_context.h`
Implements context creation and ASCE switching. `init_new_context()` initializes the lock/list/masks, chooses 3/4/5-level table format from `asce_limit`, seeds the top-level table, and constructs `mm->context.asce`; `switch_mm_irqs_off()`, `finish_arch_post_lock_switch()`, and `activate_mm()` manipulate lowcore `user_asce` plus control registers 1 and 7. Integration is with TLB flush machinery, lowcore, and thread flags like `TIF_ASCE_PRIMARY`; risk is ordering around `flush_count`, irq disabling, and CR1/CR7 programming.
