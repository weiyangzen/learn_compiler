# Research: sources/bpf-next/drivers/pinctrl/sunxi/pinctrl-sun8i-a23-r.c

Source group: `group-003064-fbaa433001e8`
Grouped report: `Docs/researches/groups/group-003064-fbaa433001e8_research.md`

## `sources/bpf-next/drivers/pinctrl/sunxi/pinctrl-sun8i-a23-r.c`
Purpose: A23 special/R pin controller with a compact PL-only pin map. `sun8i_a23_r_pins[]` exposes `s_rsb`, `s_i2c`, `s_uart`, `s_jtag`, `s_twi`, `s_pwm`, and EINT mappings; `sun8i_a23_r_pinctrl_data` sets `pin_base = PL_BASE`, `irq_banks = 1`, and `disable_strict_mode = true`. Integration is standard `sunxi_pinctrl_init()` via `allwinner,sun8i-a23-r-pinctrl`. Study note: this is a clean example of the separate R-bank pattern reused across multiple sunxi families.
