# Research: sources/bpf-next/drivers/pinctrl/sunxi/pinctrl-sun6i-a31.c

Source group: `group-003064-fbaa433001e8`
Grouped report: `Docs/researches/groups/group-003064-fbaa433001e8_research.md`

## `sources/bpf-next/drivers/pinctrl/sunxi/pinctrl-sun6i-a31.c`
Purpose: full static pinmux description for A31/A31s main PIO, including substantial variant-specific topology. Important symbols are the variant bits `PINCTRL_SUN6I_A31`/`PINCTRL_SUN6I_A31S`, the large `sun6i_a31_pins[]` table with many `SUNXI_FUNCTION_VARIANT` entries, and `sun6i_a31_pinctrl_data` (`irq_banks = 4`, `disable_strict_mode = true`); probe selects the variant through match data. Dependencies are the common sunxi pinctrl core and OF compatible selection for `allwinner,sun6i-a31-pinctrl` vs `...-a31s-pinctrl`. Risks: variant-only holes/pins can easily drift from DT expectations, and this file explicitly encodes undocumented SPDIF muxes from vendor/leaked sources, so it is a place to scrutinize for datasheet mismatches.
