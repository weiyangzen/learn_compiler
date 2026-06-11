# Research: sources/bpf-next/drivers/video/fbdev/mmp/hw/mmp_spi.c

Source group: `group-003488-150030b6da1d`
Grouped report: `Docs/researches/groups/group-003488-150030b6da1d_research.md`

## `sources/bpf-next/drivers/video/fbdev/mmp/hw/mmp_spi.c`
Registers the controller’s built-in SPI port as a Linux `spi_controller` and implements synchronous transmit-only message handling over LCD-controller registers. Key pieces are `lcd_spi_write()` with IRQ-polling completion, `lcd_spi_setup()` which switches I/O pad mode and SPI format, `lcd_spi_one_transfer()`, and `lcd_spi_register()`; dependencies include `mmp_ctrl.h` register definitions and the SPI core. Risks/study notes: transfers are serialized one word at a time with polling, only transmit is implemented, and the old-style `ctlr->transfer` callback reflects legacy SPI controller API usage.
