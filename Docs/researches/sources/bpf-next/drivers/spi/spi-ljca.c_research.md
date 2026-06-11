# Research: sources/bpf-next/drivers/spi/spi-ljca.c

Source group: `group-003305-cdd403819369`
Grouped report: `Docs/researches/groups/group-003305-cdd403819369_research.md`

## `sources/bpf-next/drivers/spi/spi-ljca.c`
USB/auxiliary-bus SPI controller shim for Intel La Jolla Cove Adapter: it packetizes SPI traffic into LJCA protocol commands (`INIT`, `READ`, `WRITE`, `WRITEREAD`, `DEINIT`) using fixed 60-byte USB buffers and a small cached state (`speed`, `mode`). It registers a minimal `spi_controller` with only CPOL/CPHA support and splits transfers into `LJCA_SPI_MAX_XFER_SIZE` chunks; study the `indicator` bit packing and divider calculation in `ljca_spi_transfer_one()`, and note the fixed-buffer protocol assumptions and limited validation of returned payload length/content.
