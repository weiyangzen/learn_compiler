# Research: sources/bpf-next/drivers/clk/stm32/stm32mp21_rcc.h

Source group: `group-001186-079b6367ea0d`
Grouped report: `Docs/researches/groups/group-001186-079b6367ea0d_research.md`

## `sources/bpf-next/drivers/clk/stm32/stm32mp21_rcc.h`
STM32MP21 RCC offset table only: it enumerates a very large MMIO layout but does not define field-level masks or shifts. Notable areas are security/privilege/config-lock registers (`RCC_SECCFGR*`, `RCC_PRIVCFGR*`, `RCC_RCFGLOCKR*`), many per-resource CID/semaphore registers (`RCC_RxCIDCFGR`, `RCC_RxSEMCR`), reset/status blocks, peripheral `*CFGR` registers, crossbar/pred/fine-divider blocks, frequency-calibration blocks, and PLL2/4/5/6/7/8 configuration ranges.

Dependencies are minimal at compile time because these are plain `#define`s, but runtime code using this header must know the bit layout from elsewhere. Integration role is to pin down the register ABI for a newer STM32 RCC design with stronger isolation and clock-routing features than MP13. Risk is high maintenance burden: skipped numbering (`R72`, `R80`-`R82`, etc.) and the sheer volume of offsets make copy/paste or SoC-revision drift hard to spot. Study note: unlike MP13, this file is mostly address topology, not programming semantics.
