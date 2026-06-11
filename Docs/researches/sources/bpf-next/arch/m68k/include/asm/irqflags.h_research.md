# Research: sources/bpf-next/arch/m68k/include/asm/irqflags.h

Source group: `group-000760-5e17a3562d65`
Grouped report: `Docs/researches/groups/group-000760-5e17a3562d65_research.md`

## `sources/bpf-next/arch/m68k/include/asm/irqflags.h`
Purpose: inline interrupt flag save/disable/enable/restore primitives using status-register manipulation. Important symbols are `arch_local_save_flags`, `arch_local_irq_disable`, `arch_local_irq_enable`, `arch_local_irq_restore`, and `arch_irqs_disabled_flags`; ColdFire and MMU/Q40 cases have distinct asm paths. Dependencies are `<asm/thread_info.h>`, `<asm/entry.h>`, `ALLOWINT`, `hardirq_count()`, and machine macros like `MACH_IS_ATARI`. Risks/study notes: this is correctness-critical low-level code; Atari special-casing and conditional enable logic mean subtle regressions can affect nesting or mask semantics.
