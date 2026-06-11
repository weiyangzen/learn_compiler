# Research: sources/bpf-next/drivers/pinctrl/sunxi/pinctrl-sun5i.c

Source group: `group-003064-fbaa433001e8`
Grouped report: `Docs/researches/groups/group-003064-fbaa433001e8_research.md`

## `sources/bpf-next/drivers/pinctrl/sunxi/pinctrl-sun5i.c`
Purpose: static pinmux database for the sun5i family, with variant filtering for A10s, A13, and GR8. Key structure is the large `sun5i_pins[]` table built from `SUNXI_PIN`, `SUNXI_PIN_VARIANT`, `SUNXI_FUNCTION[_VARIANT]`, and `SUNXI_FUNCTION_IRQ`; `sun5i_pinctrl_data` sets `irq_banks = 1` and `disable_strict_mode = true`, and probe passes the match-data bitmask into `sunxi_pinctrl_init_with_flags()`. Dependencies are the generic sunxi pinctrl core plus DT match selection via `of_device_get_match_data()`. Study notes: this file is representative of the pre-DT-driven model, and the main maintenance risk is variant-gated holes and overlapping mux claims across EMAC/TS/UART/LCD/NAND/MMC pins.
