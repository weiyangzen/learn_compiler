# Research: sources/bpf-next/drivers/pinctrl/sunxi/pinctrl-sun50i-a64-r.c

Source group: `group-003063-dba0b2cd99e5`
Grouped report: `Docs/researches/groups/group-003063-dba0b2cd99e5_research.md`

## `sources/bpf-next/drivers/pinctrl/sunxi/pinctrl-sun50i-a64-r.c`
Special/R_PIO pinctrl driver for A64 low-power pins.

Important symbols/configuration: `sun50i_a64_r_pins[]` defines `PL0-PL12`; muxes include `s_rsb`, `s_i2c`, `s_uart`, `s_jtag`, `s_pwm`, `s_cir_rx`; descriptor sets `.pin_base = PL_BASE` and `.irq_banks = 1`; probe uses `sunxi_pinctrl_init`; built-in registration via `builtin_platform_driver`.

Dependencies/integration: separate low-power controller matched by `"allwinner,sun50i-a64-r-pinctrl"`; depends on shared sunxi core and the special pin base offset.

Risks: no explicit bias or IRQ map overrides here, so behavior depends on core defaults; the `s_rsb`/`s_i2c` mux overlap is important for PMIC-facing board designs.

Study notes: this file follows the classic small R_PIO template and is simpler than later H6/A523 R blocks.
