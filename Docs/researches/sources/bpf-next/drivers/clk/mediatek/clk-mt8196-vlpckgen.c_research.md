# Research: sources/bpf-next/drivers/clk/mediatek/clk-mt8196-vlpckgen.c

Source group: `group-001111-059e8e29b45a`
Grouped report: `Docs/researches/groups/group-001111-059e8e29b45a_research.md`

## `sources/bpf-next/drivers/clk/mediatek/clk-mt8196-vlpckgen.c`
- Purpose: MT8196 Very-Low-Power clock generator, combining VLP muxes, two audio PLLs, fixed factors, and probe-time tuner initialization.
- Key symbols/config: `vlp_muxes[]`, `vlp_plls[]` built with `PLL_FENC`, `vlp_divs[]`, a local spinlock, a regmap-backed custom probe, and hard-coded tuner writes to `VLP_APLL1_TUNER_CON0`/`VLP_APLL2_TUNER_CON0`.
- Integration/deps/risks: foundational VLP provider exported by OF; depends on topckgen clocks as parents and on regmap MMIO setup. The magic tuner constants are the key hardware-specific detail, and missing that write path would likely break audio-rate behavior.
