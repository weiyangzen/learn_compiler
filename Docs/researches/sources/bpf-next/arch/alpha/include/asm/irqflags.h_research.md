# Research: sources/bpf-next/arch/alpha/include/asm/irqflags.h

Source group: `group-000676-2331da7669bb`
Grouped report: `Docs/researches/groups/group-000676-2331da7669bb_research.md`

## `sources/bpf-next/arch/alpha/include/asm/irqflags.h`
Purpose: Alpha interrupt priority level definitions and local IRQ save/restore primitives. Key symbols: `IPL_*`, `getipl()`, `arch_local_irq_disable/save/enable/restore()`, `arch_irqs_disabled()`. Depends on PAL calls `rdps`/`swpipl`; role is the arch backend for Linux interrupt flag APIs. Risks/study: disabled-state check is defined as `flags == IPL_MAX`, matching this PAL model exactly.
