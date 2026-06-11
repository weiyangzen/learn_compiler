# Research: sources/bpf-next/drivers/pinctrl/sunxi/pinctrl-sun9i-a80-r.c

Source group: `group-003064-fbaa433001e8`
Grouped report: `Docs/researches/groups/group-003064-fbaa433001e8_research.md`

## `sources/bpf-next/drivers/pinctrl/sunxi/pinctrl-sun9i-a80-r.c`
Purpose: A80 special/R pin controller spanning PL/PM/PN groups. Important configuration is `sun9i_a80_r_pins[]`, `pin_base = PL_BASE`, `irq_banks = 2`, `disable_strict_mode = true`, and `io_bias_cfg_variant = BIAS_VOLTAGE_GRP_CONFIG`, which indicates this block uses grouped I/O bias programming rather than simpler per-bank defaults. Integration is standard `sunxi_pinctrl_init()` behind `allwinner,sun9i-a80-r-pinctrl`. Study notes: sparse numbering and multiple “holes” matter here, and the grouped bias mode is electrically important ABI/config behavior, not just cosmetic metadata.
