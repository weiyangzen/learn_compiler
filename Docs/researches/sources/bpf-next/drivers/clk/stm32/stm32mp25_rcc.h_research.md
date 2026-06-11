# Research: sources/bpf-next/drivers/clk/stm32/stm32mp25_rcc.h

Source group: `group-001186-079b6367ea0d`
Grouped report: `Docs/researches/groups/group-001186-079b6367ea0d_research.md`

## `sources/bpf-next/drivers/clk/stm32/stm32mp25_rcc.h`
STM32MP25 RCC register offset map, structurally similar to MP21 but with additional resources and blocks. Compared with MP21 it adds more CID/SEM register pairs, extra reset/state registers (`RCC_C1P1RSTCSETR`, `RCC_D3DCR/DSR`), more SRAM/LP SRAM config blocks, more peripheral `*CFGR` registers, extra PLL3 and wider I/O/media/PCIe/USB3 coverage.

Like the MP21 header, this is a raw address contract rather than a full field definition header. It integrates as the SoC-specific register layout that higher-level STM32 clock/reset code will target. Risks are the same but amplified by variant skew: MP21 and MP25 are visually similar enough that accidental cross-SoC reuse would compile cleanly while touching wrong registers. Study note: treat this as a versioned register database and diff it against MP21 by subsystem, not by line number.
