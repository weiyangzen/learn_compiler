# Research: sources/bpf-next/drivers/dma/stm32/Makefile

Source group: `group-001271-7937b63265cc`
Grouped report: `Docs/researches/groups/group-001271-7937b63265cc_research.md`

## `sources/bpf-next/drivers/dma/stm32/Makefile`
- Purpose: object-file wiring for STM32 DMA drivers.
- Important symbols: `obj-$(CONFIG_STM32_DMA)`, `obj-$(CONFIG_STM32_DMAMUX)`, `obj-$(CONFIG_STM32_MDMA)`, `obj-$(CONFIG_STM32_DMA3)`.
- Dependencies: directly mirrors the Kconfig symbols.
- Integration role: determines which translation units enter the build for each selected controller/router.
- Risks: minimal in isolation; behavior is entirely configuration-driven.
- Study notes: confirms the STM32 code here is split into independent driver objects rather than one aggregated module.
