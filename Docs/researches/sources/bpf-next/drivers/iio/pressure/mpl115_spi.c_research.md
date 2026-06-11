# Research: sources/bpf-next/drivers/iio/pressure/mpl115_spi.c

Source group: `group-001960-6a0c2641aeb3`
Grouped report: `Docs/researches/groups/group-001960-6a0c2641aeb3_research.md`

## `sources/bpf-next/drivers/iio/pressure/mpl115_spi.c`
- Purpose: SPI frontend for MPL115A1.
- Key symbols: `struct mpl115_spi_buf` cached in `spi_set_drvdata()`, `mpl115_spi_read()` issuing a 4-byte transfer to fetch two adjacent bytes, and `mpl115_spi_write()` issuing a 2-byte command/value transfer.
- Dependencies/integration: reuses shared `mpl115_probe()` and PM ops; frontend-specific command encoding is `MPL115_SPI_READ/WRITE(address)`.
- Risks/study notes: SPI read path depends on a persistent per-device tx/rx buffer allocated during `init`; concurrency is expected to be serialized by the shared core lock.
