# Research: sources/bpf-next/drivers/pinctrl/sunxi/pinctrl-sun8i-a83t-r.c

Source group: `group-003064-fbaa433001e8`
Grouped report: `Docs/researches/groups/group-003064-fbaa433001e8_research.md`

## `sources/bpf-next/drivers/pinctrl/sunxi/pinctrl-sun8i-a83t-r.c`
Purpose: special-pin controller for the A83T PL bank. `sun8i_a83t_r_pins[]` provides `s_rsb`, `s_i2c`, `s_uart`, `s_jtag`, `s_pwm`, and `s_cir_rx` plus EINT wiring; `sun8i_a83t_r_pinctrl_data` sets `pin_base = PL_BASE` and `irq_banks = 1`. Integration is direct through `sunxi_pinctrl_init()` and the `allwinner,sun8i-a83t-r-pinctrl` compatible. Compared with several neighboring R-bank drivers, this descriptor does not set `disable_strict_mode`, so study whether that is intentional core behavior or just a SoC-specific choice.
