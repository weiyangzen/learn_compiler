# Research: sources/bpf-next/drivers/pinctrl/sunxi/pinctrl-sun50i-h616-r.c

Source group: `group-003063-dba0b2cd99e5`
Grouped report: `Docs/researches/groups/group-003063-dba0b2cd99e5_research.md`

## `sources/bpf-next/drivers/pinctrl/sunxi/pinctrl-sun50i-h616-r.c`
Minimal H616 R_PIO driver.

Important symbols/configuration: `sun50i_h616_r_pins[]` only defines `PL0` and `PL1`, each with `gpio_in`, `gpio_out`, `s_rsb`, and `s_i2c`; descriptor sets `.pin_base = PL_BASE`; probe uses `sunxi_pinctrl_init`.

Dependencies/integration: matched by `"allwinner,sun50i-h616-r-pinctrl"` and depends on the shared core defaults for everything except pin list and base.

Risks: no IRQ bank count or bias override is provided, so any missing hardware capability or default mismatch would have to be handled in the core; the tiny table suggests only a very small exposed always-on pin subset.

Study notes: this is the sparsest driver in the set and a useful contrast with DT-generated approaches like A523 R.
