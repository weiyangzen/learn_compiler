# Research: sources/bpf-next/drivers/irqchip/irq-stm32-exti.c

Source group: `group-002062-0a054dea06f2`
Grouped report: `Docs/researches/groups/group-002062-0a054dea06f2_research.md`

## `sources/bpf-next/drivers/irqchip/irq-stm32-exti.c`
Purpose: generic STM32 EXTI driver for F4/H7 style controllers using generic irq chips per 32-line bank. Important symbols are the bank descriptor tables (`stm32f4xx_exti_b1`, `stm32h7xx_exti_b*`), `stm32_exti_chip_data`, chained `stm32_irq_handler()`, `stm32_irq_set_type()`, and suspend/resume helpers that save trigger and mask state. Dependencies are DT-only early init, generic-chip infrastructure (`irq_alloc_domain_generic_chips`), and parent IRQs listed on the EXTI node. Integration role: the driver builds a linear domain covering all banks, configures one generic chip per bank, and dispatches chained parent interrupts by walking bank pending bits. Risks/study notes: only edge triggers are accepted in `stm32_exti_set_type()`; suspend rewrites IMR to wake-active mask, so wake configuration correctness depends on generic-chip wake bookkeeping.
