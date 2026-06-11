# Research: sources/bpf-next/drivers/iio/pressure/ms5611_spi.c

Source group: `group-001960-6a0c2641aeb3`
Grouped report: `Docs/researches/groups/group-001960-6a0c2641aeb3_research.md`

## `sources/bpf-next/drivers/iio/pressure/ms5611_spi.c`
- Purpose: SPI frontend for MS5611/MS5607.
- Key symbols: `spi_w8r16be()` for PROM, `spi_write_then_read()` for reset and ADC, and the alignment-sensitive use of `&osr->cmd`.
- Dependencies/integration: sets `SPI_MODE_0`, clamps speed to 20 MHz, and delegates the rest to the shared core.
- Risks/study notes: the word-alignment constraint from `ms5611.h` is directly relevant here; changing `struct ms5611_osr` layout would be dangerous.
