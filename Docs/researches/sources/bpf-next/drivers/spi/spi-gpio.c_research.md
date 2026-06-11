# Research: sources/bpf-next/drivers/spi/spi-gpio.c

Source group: `group-003304-40be8ad5162d`
Grouped report: `Docs/researches/groups/group-003304-40be8ad5162d_research.md`

## `sources/bpf-next/drivers/spi/spi-gpio.c`
- Purpose: generic GPIO bitbanged SPI host for systems without usable native SPI hardware.
- Important symbols/config: `struct spi_gpio` stores GPIO descriptors and `spi_bitbang`. `setsck()`, `setmosi()`, `getmiso()` are the low-level pin hooks; `spi_gpio_txrx_word_mode{0..3}()` and `spi_gpio_spec_txrx_word_mode{0..3}()` select CPOL/CPHA and LSB/MSB paths; `spi_gpio_chipselect()`, `spi_gpio_set_direction()`, and `spi_gpio_set_mosi_idle()` handle CS and 3-wire turnaround.
- Dependencies/integration: wraps the SPI bitbang framework, GPIO descriptor API, firmware node or platform-data based CS discovery, and registers as a normal SPI controller.
- Risks: no real clock-rate control (`spidelay()` is empty), so achievable speed is CPU/GPIO overhead bound; 3-wire direction changes can be electrically sensitive; missing MOSI/MISO is supported only through controller flags and specialized callbacks.
- Study notes: this is mostly glue around `spi_bitbang`; the separate “spec” tx/rx callbacks exist to let the compiler optimize out flag checks when TX/RX capability is fixed.
