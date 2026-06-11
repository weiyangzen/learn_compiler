# Research: sources/bpf-next/drivers/spi/spi-ch341.c

Source group: `group-003302-7ec63dcc1048`
Grouped report: `Docs/researches/groups/group-003302-7ec63dcc1048_research.md`

## `sources/bpf-next/drivers/spi/spi-ch341.c`
- Purpose: USB-to-SPI host driver for the CH341A adapter using vendor bulk commands to emulate SPI transfers and CS control.
- Important symbols/configuration: `struct ch341_spi_dev` stores USB pipes, URB, and small fixed TX/RX buffers; `ch341_set_cs()` sends `UIO_STREAM` commands; `ch341_transfer_one()` sends one `SPI_STREAM` packet and immediately reads the reply; fixed packet size is `CH341_PACKET_LENGTH` (32 bytes).
- Dependencies: USB core bulk messaging/URBs and SPI core host APIs. The driver also auto-creates a child device via static `spi_board_info chip`.
- Integration role: registers a SPI controller on USB probe and then instantiates a fixed `"spi-ch341a"` device on that bus.
- Risks: transfer helper assumes `trans->tx_buf` is valid and copies from it unconditionally; `len` is capped to 32 bytes so larger transfers are truncated rather than segmented; background RX URB is submitted but not integrated into transfer completion.
- Study notes: this is a minimal adapter driver rather than a robust SPI engine. The static child creation and single-packet transfer path are the main behavioral constraints.
