# Research: sources/bpf-next/drivers/pinctrl/sunxi/pinctrl-sun8i-v3s.c

Source group: `group-003064-fbaa433001e8`
Grouped report: `Docs/researches/groups/group-003064-fbaa433001e8_research.md`

## `sources/bpf-next/drivers/pinctrl/sunxi/pinctrl-sun8i-v3s.c`
Purpose: shared driver for V3 and V3s with variant-gated pin presence. Key symbols are `PINCTRL_SUN8I_V3`/`PINCTRL_SUN8I_V3S`, the many `SUNXI_PIN_VARIANT` entries in `sun8i_v3s_pins[]`, `sun8i_v3s_pinctrl_irq_bank_map[] = { 1, 2 }`, and `sun8i_v3s_pinctrl_data` with `irq_read_needs_mux = true`; probe passes match-data flags into `sunxi_pinctrl_init_with_flags()`. Integration depends on the compatible choosing the right physical subset. Main risk is using the wrong compatible: V3-only pads/functions are explicitly compiled into the shared table and filtered only by the variant mask.
