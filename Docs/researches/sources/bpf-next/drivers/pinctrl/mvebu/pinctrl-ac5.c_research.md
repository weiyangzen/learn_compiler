# Research: sources/bpf-next/drivers/pinctrl/mvebu/pinctrl-ac5.c

Source group: `group-003012-dfe02a534787`
Grouped report: `Docs/researches/groups/group-003012-dfe02a534787_research.md`

## `sources/bpf-next/drivers/pinctrl/mvebu/pinctrl-ac5.c`
- AC5 SoC description file using the shared mvebu MPP core: it defines MPP 0..45 modes, one MMIO controller block, a single GPIO range of 46 pins, and a built-in platform driver.
- Important symbols are `ac5_mpp_modes[]`, `ac5_mpp_controls[]`, `ac5_mpp_gpio_ranges[]`, and the probe routine that fills `mvebu_pinctrl_soc_info` then calls `mvebu_pinctrl_simple_mmio_probe()`.
- Integration is purely data-driven through `pinctrl-mvebu.h`. Study note: function coverage includes SDIO, NAND, SPI, multiple UARTs, I2C, PTP, syncE, LEDs, and Ethernet MDIO paths on shared pins.
