# Research: sources/bpf-next/drivers/pinctrl/mvebu/pinctrl-armada-370.c

Source group: `group-003012-dfe02a534787`
Grouped report: `Docs/researches/groups/group-003012-dfe02a534787_research.md`

## `sources/bpf-next/drivers/pinctrl/mvebu/pinctrl-armada-370.c`
- Armada 370 MPP description file for the common mvebu core, enumerating mode options for pins 0..65 and the associated GPIO ranges.
- Important symbols are `mv88f6710_mpp_modes[]`, `mv88f6710_mpp_controls[]`, and `mv88f6710_mpp_gpio_ranges[]`; the table mixes `gpio` and `gpo` entries, plus peripherals such as GE, UART, I2C, SD, SATA, SPI, TDM, and audio.
- Integration is the same probe pattern as AC5. Study note: `soc->nmodes = ARRAY_SIZE(mv88f6710_mpp_modes)` matches the control span here, so the description is internally consistent.
