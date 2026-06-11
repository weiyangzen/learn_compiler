# Research: sources/bpf-next/include/linux/gpio-pxa.h

Source group: `group-003759-1234ac02f2b3`
Grouped report: `Docs/researches/groups/group-003759-1234ac02f2b3_research.md`

## `sources/bpf-next/include/linux/gpio-pxa.h`
Purpose: PXA-specific legacy GPIO helpers and platform data declarations. Key symbols/configuration: `GPIO_bit()`, `gpio_to_bank()`, global `pxa_last_gpio`, `pxa_irq_to_gpio()`, and `struct pxa_gpio_platform_data`. Dependencies/integration: board/platform code for old PXA GPIO/IRQ mapping. Risks/study notes: header documents GPIO-number holes on some SoCs, so consumers must not assume dense numbering.
