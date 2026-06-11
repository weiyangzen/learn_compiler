# Research: sources/bpf-next/drivers/pinctrl/sunxi/pinctrl-sun55i-a523.c

Source group: `group-003064-fbaa433001e8`
Grouped report: `Docs/researches/groups/group-003064-fbaa433001e8_research.md`

## `sources/bpf-next/drivers/pinctrl/sunxi/pinctrl-sun55i-a523.c`
Purpose: minimal SoC wrapper for A523 using the generic DT-driven sunxi pin builder rather than a handwritten `sunxi_desc_pin` table. Important symbols are `a523_nr_bank_pins` (11-bank geometry), `a523_irq_bank_map`/`a523_irq_bank_muxes`, and `a523_pinctrl_data` with `irq_read_needs_mux = true` plus `io_bias_cfg_variant = BIAS_VOLTAGE_PIO_POW_MODE_SEL`. Integration is through `sunxi_pinctrl_dt_table_init(..., SUNXI_PINCTRL_NEW_REG_LAYOUT | SUNXI_PINCTRL_ELEVEN_BANKS)` and the `allwinner,sun55i-a523-pinctrl` OF match. Main risk is that mux/function coverage is delegated to DT children, so bad `pins`/`allwinner,pinmux` data will not be caught by any SoC-local static table here.
