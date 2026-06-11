# Research: sources/bpf-next/drivers/iio/pressure/hsc030pa_spi.c

Source group: `group-001960-6a0c2641aeb3`
Grouped report: `Docs/researches/groups/group-001960-6a0c2641aeb3_research.md`

## `sources/bpf-next/drivers/iio/pressure/hsc030pa_spi.c`
- Purpose: SPI transport shim for the same Honeywell HSC/SSC family.
- Key symbols: `hsc_spi_recv()` waits `HSC_RESP_TIME_MS` then calls `spi_read()` into the shared buffer; `hsc_spi_probe()` passes `hsc_spi_recv` into `hsc_common_probe()`.
- Dependencies/integration: same DT compatible and device name as the I2C variant; imports shared namespace `IIO_HONEYWELL_HSC030PA`.
- Risks/study notes: no SPI capability/config checks here, so bus mode assumptions must be satisfied by board setup or common code.
