# Research: sources/bpf-next/drivers/clk/stm32/stm32mp13_rcc.h

Source group: `group-001186-079b6367ea0d`
Grouped report: `Docs/researches/groups/group-001186-079b6367ea0d_research.md`

## `sources/bpf-next/drivers/clk/stm32/stm32mp13_rcc.h`
STM32MP13 RCC register map and bitfield catalog for the clock/reset controller. It defines the MMIO offsets for almost every RCC block (`RCC_PLL*`, `RCC_MP_*EN*`, `RCC_*RST*`, `RCC_*SECSR`, `RCC_VERR/IDR/SIDR`) plus field macros built from `BIT()`, `GENMASK()`, and explicit `*_SHIFT` constants.

This header is the hardware ABI for STM32MP13 clock, reset, low-power, and security handling. The most important symbols are the security/privilege-adjacent registers (`RCC_SECCFGR`, `*_SECSR`, secure/non-secure enable banks), PLL configuration fields, mux/divider selectors, and paired `SETR/CLRR` registers that imply write-one set/clear semantics. Main risk is silent misuse of offsets or field widths: many blocks are duplicated across APB/AHB/security/LP domains, and several fields require matching `MASK`+`SHIFT` handling rather than raw bit writes. Study note: the file is easier to reason about by grouping it into register families rather than reading linearly.
