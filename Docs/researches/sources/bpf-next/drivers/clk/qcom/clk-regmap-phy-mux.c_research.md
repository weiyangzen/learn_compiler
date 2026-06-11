# Research: sources/bpf-next/drivers/clk/qcom/clk-regmap-phy-mux.c

Source group: `group-001124-dd8173b13b8f`
Grouped report: `Docs/researches/groups/group-001124-dd8173b13b8f_research.md`

## `sources/bpf-next/drivers/clk/qcom/clk-regmap-phy-mux.c`
- Models a PHY/reference source selector as a clock whose enabled state means “using PHY source” and disabled means “parked on reference source”.
- Core logic is `phy_mux_is_enabled()`, `phy_mux_enable()`, `phy_mux_disable()`, and exported `clk_regmap_phy_mux_ops`.
- Risks/study notes: only two encodings are considered valid; unexpected values trigger `WARN_ON`; this is a semantic adapter, not a true gate, so enable/disable behavior is about source parking.
