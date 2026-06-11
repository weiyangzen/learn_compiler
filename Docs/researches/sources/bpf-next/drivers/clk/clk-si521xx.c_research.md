# Research: sources/bpf-next/drivers/clk/clk-si521xx.c

Source group: `group-001097-fa3acff996f8`
Grouped report: `Docs/researches/groups/group-001097-fa3acff996f8_research.md`

## `sources/bpf-next/drivers/clk/clk-si521xx.c`
- Purpose: I2C/regmap driver for Skyworks Si521xx PCIe clock generators, exporting each populated differential output and controlling its output-enable bit.
- Key symbols/config: OE/register layout encoding via `SI521XX_OE_MAP(...)`, `si521xx_diff_idx_to_reg_bit()` to map logical output indices to control bits, fixed `4x` parent-rate relationship in the clock ops, and DT property `skyworks,out-amplitude-microvolt`.
- Dependencies/integration/risks: uses a custom 1-byte regmap protocol, registers each DIFF output with `CLK_SET_RATE_PARENT`, adds a phandle provider by index, and syncs cached register state on suspend/resume; OF match data for `"skyworks,si52147"` uses a different OE map than the I2C ID table, which is the most obvious thing to verify before trusting channel population.
