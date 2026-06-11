# Research: sources/bpf-next/drivers/pinctrl/sunxi/pinctrl-sun9i-a80.c

Source group: `group-003064-fbaa433001e8`
Grouped report: `Docs/researches/groups/group-003064-fbaa433001e8_research.md`

## `sources/bpf-next/drivers/pinctrl/sunxi/pinctrl-sun9i-a80.c`
Purpose: large static pinctrl for the main A80 PIO with five IRQ banks and grouped bias control. The big `sun9i_a80_pins[]` table mixes GMAC, NAND/NAND0_B, MMC, LCD/LVDS0/LVDS1, CSI/TS, SPI, UART, I2C, HDMI, PWM, and MCSI; `sun9i_a80_pinctrl_data` sets `irq_banks = 5`, `disable_strict_mode = true`, and `io_bias_cfg_variant = BIAS_VOLTAGE_GRP_CONFIG`. Integration is a simple `sunxi_pinctrl_init()` driver. Risk profile is high because of sheer surface area: many hole ranges, alternate storage buses, and multiple display/GMAC/camera overlaps make this table a likely source of subtle board-level mux bugs.
