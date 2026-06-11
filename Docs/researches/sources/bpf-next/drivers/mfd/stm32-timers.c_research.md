# Research: sources/bpf-next/drivers/mfd/stm32-timers.c

Source group: `group-002295-3c82317d6a9a`
Grouped report: `Docs/researches/groups/group-002295-3c82317d6a9a_research.md`

## `sources/bpf-next/drivers/mfd/stm32-timers.c`
**Purpose:** STM32 general-purpose timer parent with shared regmap, optional DMA-burst service, IRQ discovery, hardware capability probing, and child population. **Key symbols:** exported `stm32_timers_dma_burst_read()`, DMA channel acquisition by semantic names, `stm32_timers_probe_hwcfgr()`, IRQ-name table. **Dependencies/integration:** children are OF-populated and can use parent drvdata for regmap/clock/IRQ/DMA resources; optional DMA channels are requested directly from the DMA engine. **Risks/study notes:** DMA support is best-effort and partially optional, but non-`-ENODEV` channel request errors fail probe; removal intentionally avoids pure devm ordering to depopulate children before releasing DMA, which is an important lifetime detail.
