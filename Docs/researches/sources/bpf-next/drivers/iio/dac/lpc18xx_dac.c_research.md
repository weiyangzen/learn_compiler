# Research: sources/bpf-next/drivers/iio/dac/lpc18xx_dac.c

Source group: `group-001943-c07956f8ce6a`
Grouped report: `Docs/researches/groups/group-001943-c07956f8ce6a_research.md`

## `sources/bpf-next/drivers/iio/dac/lpc18xx_dac.c`
- Purpose: simple MMIO IIO DAC driver for the NXP LPC18xx on-chip DAC, with direct raw writes and scale from `vref`.
- Important symbols/config: `LPC18XX_DAC_CR` value field is 10-bit shifted by 6; write path always sets `LPC18XX_DAC_CR_BIAS` and enables `LPC18XX_DAC_CTRL_DMA_ENA` after each raw write.
- Dependencies/integration/risk: depends on platform MMIO, clock, regulator, mutex; unsupported features are explicitly documented as interrupts and DMA despite `DMA_ENA` being written in control register. Study note: channel ABI is minimal and there is no powerdown or buffered mode exposure.
