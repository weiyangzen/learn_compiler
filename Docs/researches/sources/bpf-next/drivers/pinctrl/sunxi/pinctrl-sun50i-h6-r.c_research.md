# Research: sources/bpf-next/drivers/pinctrl/sunxi/pinctrl-sun50i-h6-r.c

Source group: `group-003063-dba0b2cd99e5`
Grouped report: `Docs/researches/groups/group-003063-dba0b2cd99e5_research.md`

## `sources/bpf-next/drivers/pinctrl/sunxi/pinctrl-sun50i-h6-r.c`
R_PIO pinctrl driver for H6, covering `PL` and `PM` banks.

Important symbols/configuration: `sun50i_h6_r_pins[]` exposes `s_rsb`, `s_i2c`, `s_uart`, `s_jtag`, `s_pwm`, `s_cir_rx`, `s_w1`, and `1wire`; descriptor sets `.pin_base = PL_BASE`, `.irq_banks = 2`, and `BIAS_VOLTAGE_PIO_POW_MODE_SEL`; probe uses `sunxi_pinctrl_init`.

Dependencies/integration: matched by `"allwinner,sun50i-h6-r-pinctrl"`; depends on core support for the newer `POW_MODE_SEL` bias register scheme.

Risks: mixed naming `s_w1` vs `1wire` reflects hardware/domain quirks and could confuse binding expectations; multi-bank R_PIO makes IRQ routing slightly more complex than earlier single-bank designs.

Study notes: H6 R_PIO is a transition point where bias-control variant changes from `*_CTL` to `*_SEL`.
