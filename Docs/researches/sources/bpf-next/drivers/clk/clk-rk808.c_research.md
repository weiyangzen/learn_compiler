# Research: sources/bpf-next/drivers/clk/clk-rk808.c

Source group: `group-001097-fa3acff996f8`
Grouped report: `Docs/researches/groups/group-001097-fa3acff996f8_research.md`

## `sources/bpf-next/drivers/clk/clk-rk808.c`
- Purpose: provides RK808-family PMIC 32.768 kHz clock outputs, with an always-available `clkout1` and variant-specific control of `clkout2`.
- Key symbols/config: `struct rk808_clkout`, separate ops for RK808-style and RK817/RK809-style control registers, `rkpmic_get_ops()` variant switch, and `of_clk_rk808_get()` index-based provider.
- Dependencies/integration/risks: probe inherits the parent MFD OF node, pulls the PMIC regmap from the parent, registers two clocks, and exposes them through `devm_of_clk_add_hw_provider()`; `rk817_clkout2_is_prepared()` converts regmap read failures into `0`, which hides errors; all rates are hardcoded to 32768 Hz.
