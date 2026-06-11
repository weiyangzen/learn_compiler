# Research: sources/bpf-next/drivers/clk/clk-rp1.c

Source group: `group-001097-fa3acff996f8`
Grouped report: `Docs/researches/groups/group-001097-fa3acff996f8_research.md`

## `sources/bpf-next/drivers/clk/clk-rp1.c`
- Purpose: full clock manager for Raspberry Pi RP1, modeling PLL cores, primary/secondary channels, phase outputs, general clocks, and externally managed variable-rate sources.
- Key symbols/config: descriptor-driven registration via `struct rp1_clk_desc` and `REGISTER_PLL/REGISTER_CLK`, huge register map definitions, onecell indices from `dt-bindings/clock/raspberrypi,rp1-clocks.h`, special cached-rate coupling for `pll_audio_core`/`pll_audio`/`clk_i2s`, and placeholder `varsrc` clocks for MIPI byte clocks.
- Dependencies/integration/risks: uses MMIO through a regmap with driver-managed spinlocking, publishes a `clk_hw_onecell_data`, and relies heavily on parent tables encoded in static descriptors; file-scope globals and static descriptors suggest single-instance assumptions; several power-state helpers look semantically surprising (`*_is_on` checks PD/RST bits, `*_off` writes zero), so hardware meaning of those bits is a key audit point.
