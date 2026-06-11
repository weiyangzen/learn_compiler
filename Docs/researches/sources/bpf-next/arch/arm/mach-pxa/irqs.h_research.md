# Research: sources/bpf-next/arch/arm/mach-pxa/irqs.h

Source group: `group-000708-4f50ce700e7f`
Grouped report: `Docs/researches/groups/group-000708-4f50ce700e7f_research.md`

## `sources/bpf-next/arch/arm/mach-pxa/irqs.h`
Purpose: canonical IRQ-number layout for PXA SoCs plus GPIO IRQ translation. Key symbols/config: `PXA_IRQ(x)`, specific IRQ assignments for SSP/UART/MMC/RTC/etc., `PXA_GPIO_IRQ_BASE`, `PXA_GPIO_TO_IRQ(x)`, and `PXA_NR_IRQS`. Dependencies/integration: nearly every PXA board/SoC file uses these macros for resources and wakeup logic. Risks/study notes: some numeric slots are reused by different SoC variants (`IRQ_MSL` vs `IRQ_SSP3`, etc.), so code must be family-aware.
