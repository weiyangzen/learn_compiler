# Research: sources/bpf-next/drivers/spi/spi-butterfly.c

Source group: `group-003301-eca559b1f21e`
Grouped report: `Docs/researches/groups/group-003301-eca559b1f21e_research.md`

## `sources/bpf-next/drivers/spi/spi-butterfly.c`
- Purpose: parport-based SPI bitbang adapter for the AVR Butterfly board, exposing an SPI bus over a custom parallel-port cable and auto-registering a DataFlash device.
- Key symbols: `struct butterfly` embeds `struct spi_bitbang`, parport state, cached output byte, and prebuilt `spi_board_info`. `setsck()`, `setmosi()`, `getmiso()`, and `butterfly_chipselect()` provide the glue required by `spi-bitbang-txrx.h`. `butterfly_txrx_word_mode0()` selects SPI mode 0 via `bitbang_txrx_be_cpha0()`.
- Integration role: `butterfly_attach()` claims the parport, powers/resets the board, starts the bitbang SPI controller, and creates an `mtd_dataflash` child device with hard-coded partitioning. `butterfly_detach()` unregisters everything and powers the board down.
- Dependencies/integration: parport subsystem, SPI bitbang framework, SPI flash/DataFlash support, MTD partitions, and a physical board/cable convention documented outside this file.
- Risks: the driver uses a global singleton `butterfly`, so only one adapter is supported. It assumes the hardware is present and does not probe selectively. Bus number `42`, partitions, and flash registration are hard-coded, making it tightly tailored to one setup.
- Study notes: this is a classic example of a small glue driver built on `spi_bitbang`: almost all controller logic is expressed as pin toggles plus a board-specific attach/detach sequence.
