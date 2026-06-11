# Research: sources/bpf-next/drivers/pinctrl/sunxi/pinctrl-sun8i-h3.c

Source group: `group-003064-fbaa433001e8`
Grouped report: `Docs/researches/groups/group-003064-fbaa433001e8_research.md`

## `sources/bpf-next/drivers/pinctrl/sunxi/pinctrl-sun8i-h3.c`
Purpose: static main H3 pinmux table. `sun8i_h3_pins[]` maps UART/JTAG/SIM/I2C/SPI/SPDIF/I2S/EMAC/CSI/TS/MMC functions, while `sun8i_h3_pinctrl_data` sets `irq_banks = 2`, `irq_read_needs_mux = true`, and `disable_strict_mode = true`; probe is a plain `sunxi_pinctrl_init()`. Dependencies are limited to the sunxi core and OF match. Risks mirror the R-driver: interrupt behavior depends on mux state, and the table has several dense overlaps on A/D/E/G banks that are easy to misconfigure in board DTs.
