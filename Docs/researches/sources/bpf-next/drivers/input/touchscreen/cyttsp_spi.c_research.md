# Research: sources/bpf-next/drivers/input/touchscreen/cyttsp_spi.c

Source group: `group-002033-ddc1debfa24d`
Grouped report: `Docs/researches/groups/group-002033-ddc1debfa24d_research.md`

## `sources/bpf-next/drivers/input/touchscreen/cyttsp_spi.c`
- Purpose: SPI transport wrapper for TTSP Gen3 core.
- Important symbols: `cyttsp_spi_xfer()` builds Cypress full-duplex command frames, checks protocol ACK bytes `0x62/0x9D`, and supports read/write opcodes; wrapper bus ops feed the shared core.
- Configuration/dependencies: depends on SPI mode 0, 8-bit words, scratch buffer size `CY_SPI_DATA_BUF_SIZE`, and shared PM via `cyttsp_pm_ops`.
- Integration role: `probe()` configures the SPI device, then calls `cyttsp_probe()` with a larger transfer buffer because SPI uses shared TX/RX staging.
- Risks/study notes: ACK validation is the real success criterion even if `spi_sync()` reported an error; read path uses two transfers in one message and assumes command/data phasing exactly matches device expectations.
