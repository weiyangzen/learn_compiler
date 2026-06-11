# Research: sources/bpf-next/drivers/spi/spi-meson-spifc.c

Source group: `group-003305-cdd403819369`
Grouped report: `Docs/researches/groups/group-003305-cdd403819369_research.md`

## `sources/bpf-next/drivers/spi/spi-meson-spifc.c`
Regmap-based Amlogic SPI flash controller host that transfers through a 64-byte internal buffer, chunking larger `spi_transfer`s and toggling AHB mode around user transfers. Important symbols are `REG_USER*`, `REG_SLAVE`, `meson_spifc_txrx()`, and the runtime/system PM hooks; integration is as a generic `spi_controller` rather than SPI-mem-specific code, and study notes should include the fixed 8-bit BPW, one-chipselect model, and raw 32-bit buffer copies that assume compatible alignment/endianness.
