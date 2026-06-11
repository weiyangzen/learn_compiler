# Research: sources/bpf-next/arch/powerpc/include/asm/interrupt.h

Source group: `group-000812-1943efdbb649`
Grouped report: `Docs/researches/groups/group-000812-1943efdbb649_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/interrupt.h`
- Purpose: interrupt-vector constants plus the main architecture-side interrupt handler wrapper framework and entry/exit preparation logic.
- Important symbols: `INTERRUPT_*` vector constants, soft-mask debug macro `INT_SOFT_MASK_BUG_ON`, helpers `interrupt_enter_prepare()`, `interrupt_async_enter_prepare()`, `interrupt_nmi_enter_prepare()`, `interrupt_nmi_exit_prepare()`, wrapper-definition macros `DEFINE_INTERRUPT_HANDLER*`, many handler declarations, `interrupt_cond_local_irq_enable()`, syscall/exit prototypes.
- Dependencies/integration: deeply tied to `hw_irq.h`, PACA soft masking, KUAP, context tracking, ftrace, runlatch, nap handling, and restart/soft-mask tables.
- Risks/study notes: this is one of the most integration-heavy headers in the set. NMI entry has multiple special cases to avoid unsafe `nmi_enter()` in real mode or with certain memory layouts. The wrapper macros define the contract for all low-level handlers.
