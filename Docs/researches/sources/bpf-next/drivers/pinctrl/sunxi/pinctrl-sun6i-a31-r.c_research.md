# Research: sources/bpf-next/drivers/pinctrl/sunxi/pinctrl-sun6i-a31-r.c

Source group: `group-003064-fbaa433001e8`
Grouped report: `Docs/researches/groups/group-003064-fbaa433001e8_research.md`

## `sources/bpf-next/drivers/pinctrl/sunxi/pinctrl-sun6i-a31-r.c`
Purpose: pinctrl for the A31 “R”/special pin bank, not the main PIO block. The visible surface is small: `sun6i_a31_r_pins[]` covers PL/PM pins with `s_i2c`, `s_p2wi`, `s_uart`, `s_ir`, `s_jtag`, `1wire`, `rtc`, and bank-local IRQ descriptors; `sun6i_a31_r_pinctrl_data` sets `pin_base = PL_BASE`, `irq_banks = 2`, and `disable_strict_mode = true`. Integration is a straightforward `sunxi_pinctrl_init()` behind the `allwinner,sun6i-a31-r-pinctrl` compatible. Risk/study point: because this is an R_PIO block, pin numbering and IRQ-bank numbering are offset from the main controller and must be read with `PL_BASE` in mind.
