# Research: sources/bpf-next/drivers/pinctrl/sunxi/pinctrl-sun8i-a83t.c

Source group: `group-003064-fbaa433001e8`
Grouped report: `Docs/researches/groups/group-003064-fbaa433001e8_research.md`

## `sources/bpf-next/drivers/pinctrl/sunxi/pinctrl-sun8i-a83t.c`
Purpose: full A83T main pinctrl with broad mux coverage across audio, NAND/MMC, GMAC, LCD/LVDS, CSI/CCIR, HDMI, and UART/I2C blocks. Important symbols are the large `sun8i_a83t_pins[]` table and `sun8i_a83t_pinctrl_data` with `irq_banks = 3`; unlike some siblings, there is no variant flagging or strict-mode override. Integration is a single-compatible `sunxi_pinctrl_init()` driver. Main risk is the density of multiplexing on D/E/G/H banks, particularly GMAC vs LCD/LVDS and CSI vs CCIR/UART4.
