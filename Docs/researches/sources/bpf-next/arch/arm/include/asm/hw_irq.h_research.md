# Research: sources/bpf-next/arch/arm/include/asm/hw_irq.h

Source group: `group-000692-6d084011f515`
Grouped report: `Docs/researches/groups/group-000692-6d084011f515_research.md`

## `sources/bpf-next/arch/arm/include/asm/hw_irq.h`
Purpose: small ARM IRQ fallback helpers. `ack_bad_irq()` increments `irq_err_count` and logs the unexpected vector; `ARCH_IRQ_INIT_FLAGS` marks IRQ descriptors no-request/no-probe initially. Integration role is generic IRQ-core customization. Risks/study: logging on bad IRQs is direct and unconditional.
