# Research: sources/bpf-next/arch/arm/include/asm/irqflags.h

Source group: `group-000692-6d084011f515`
Grouped report: `Docs/researches/groups/group-000692-6d084011f515_research.md`

## `sources/bpf-next/arch/arm/include/asm/irqflags.h`
Purpose: local IRQ/FIQ/abort masking primitives. Important symbols are `arch_local_irq_save/restore/enable/disable`, `arch_local_save_flags`, `arch_irqs_disabled_flags`, and FIQ/abort control macros, with separate implementations for ARMv6+ vs older cores and special handling for v7M `primask`. Depends on `ptrace.h` PSR bits and generic irqflags glue; this is the base interrupt state primitive used everywhere. Risks/study: semantics differ materially between v7M and classic ARM CPSR, and only IRQ state is examined by `arch_irqs_disabled_flags()`.
