# Research: sources/bpf-next/drivers/mfd/stmpe-spi.c

Source group: `group-002295-3c82317d6a9a`
Grouped report: `Docs/researches/groups/group-002295-3c82317d6a9a_research.md`

## `sources/bpf-next/drivers/mfd/stmpe-spi.c`
**Purpose:** SPI transport shim for STMPE variants. **Key symbols:** register/block read-write wrappers, `spi_init()` hook that optionally programs `STMPE811_REG_SPI_CFG`, static `spi_ci`, speed cap check at 1 MHz. **Dependencies/integration:** defers device model, IRQ domain, and child creation to `stmpe_probe()`. **Risks/study notes:** block transfers are implemented as repeated single-register accesses, so throughput is low but semantics are simple; write order in `spi_block_write()` is reverse over the input buffer while incrementing register, which is worth understanding against device SPI framing expectations.
