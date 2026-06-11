# Research: sources/bpf-next/drivers/nfc/st-nci/spi.c

Source group: `group-002926-d6b14aa2276f`
Grouped report: `Docs/researches/groups/group-002926-d6b14aa2276f_research.md`

## `sources/bpf-next/drivers/nfc/st-nci/spi.c`
Purpose: SPI transport for ST-NCI chips using the same NDLC framing as I2C.

Important symbols/configuration: `st_nci_spi_write` uses full-duplex `spi_sync_transfer`, capturing simultaneous RX data; `st_nci_spi_read` mirrors the I2C framing model with 4-byte header plus payload.

Dependencies/integration: plugs into `ndlc_probe/remove`, uses RESET GPIO, ACPI/OF matching, and propagates SE presence flags.

Risks/study notes: write-side synchronous RX can inject received data back into NDLC during transmit, so ordering is more complex than I2C. Invalid length sets `hard_fault = 1`, not a standard negative errno.
