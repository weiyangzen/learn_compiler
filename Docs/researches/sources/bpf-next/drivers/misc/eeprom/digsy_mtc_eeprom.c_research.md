# Research: sources/bpf-next/drivers/misc/eeprom/digsy_mtc_eeprom.c

Source group: `group-002302-83ac020a1d3f`
Grouped report: `Docs/researches/groups/group-002302-83ac020a1d3f_research.md`

## `sources/bpf-next/drivers/misc/eeprom/digsy_mtc_eeprom.c`
- Purpose: Board-specific helper that instantiates a GPIO-bitbanged SPI bus and a `eeprom-93xx46` device for DigsyMTC display configuration EEPROMs.
- Important symbols/config:
  - Hard-coded GPIO numbers for CLK/CS/DI/DO/OE.
  - `gpiod_lookup_table`, `software_node` with `"data-size" = 8`, and static `spi_board_info`.
  - `digsy_mtc_eeprom_devices_init()` installs lookup table, board info, software node, and registers `spi_gpio` platform device at initcall time.
- Dependencies/integration:
  - Depends on `GPIO_MPC5200`, `SPI_GPIO`, and the 93xx46 EEPROM driver.
- Risks:
  - Source comment already calls out the design problem: static GPIO grabbing instead of proper DT-described devices.
  - Fixed GPIO numbers and bus ID make it highly board-specific and fragile.
- Study notes: This is compatibility glue, not a reusable EEPROM core.
