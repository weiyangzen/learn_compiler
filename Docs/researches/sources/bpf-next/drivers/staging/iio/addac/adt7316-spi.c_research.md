# Research: sources/bpf-next/drivers/staging/iio/addac/adt7316-spi.c

Source group: `group-003318-d5c8a114359b`
Grouped report: `Docs/researches/groups/group-003318-d5c8a114359b_research.md`

## `sources/bpf-next/drivers/staging/iio/addac/adt7316-spi.c`
- Purpose: SPI transport adapter for the ADT7316/751x common driver.
- Key symbols: SPI command constants, `adt7316_spi_multi_read()` / `_write()`, three initial dummy writes in probe to switch the part from default I2C mode to SPI mode, then delegation to `adt7316_probe()`.
- Dependencies/integration: uses the shared `adt7316_bus` abstraction and common PM ops; enforces `ADT7316_SPI_MAX_FREQ_HZ`.
- Risks/study notes: the transport-specific SPI mode-switch sequence is critical and hardware-specific; multi-write buffers are stack-allocated to `ADT7316_REG_MAX_ADDR + 2`, so constant correctness matters.
