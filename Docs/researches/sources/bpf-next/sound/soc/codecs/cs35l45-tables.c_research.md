# Research: sources/bpf-next/sound/soc/codecs/cs35l45-tables.c

Source group: `group-004276-2d43074356e6`
Grouped report: `Docs/researches/groups/group-004276-2d43074356e6_research.md`

## `sources/bpf-next/sound/soc/codecs/cs35l45-tables.c`
- Purpose: CS35L45 hardware description tables and helpers: init patch, register defaults/access policy, transport regmap configs, and PLL frequency lookup.
- Important symbols/config:
  - `cs35l45_patch` and `cs35l45_apply_patch()`: early silicon/programming workaround sequence, including hidden key writes and boost/error-release tuning.
  - `cs35l45_defaults`: regcache reset image for block enables, ASP, DSP rates, mixer sources, IRQ masks, and GPIO defaults.
  - `cs35l45_readable_reg()`, `cs35l45_volatile_reg()`: explicit access/caching rules over normal regs plus DSP memory windows.
  - `cs35l45_i2c_regmap`, `cs35l45_spi_regmap`: same logical map, SPI adds `pad_bits = 16`.
  - `cs35l45_pll_refclk_freq`, `cs35l45_get_clk_freq_id()`: discrete PLL refclk encoding table.
- Dependencies: Linux regmap and the chip-private constants in `cs35l45.h`.
- Integration role: foundational table file shared by bus bindings and the core driver; the exported regmap configs and clock lookup are part of the internal module ABI.
- Risks:
  - Hidden-register patching is opaque; changes require vendor documentation.
  - Readable/volatile ranges include large DSP memory apertures, so cache policy mistakes could be expensive or dangerous.
  - PLL helper only supports enumerated frequencies; unsupported BCLK/sysclk rates fail hard.
- Study notes: this file defines most of the CS35L45 register personality. It is the best place to start when mapping symbols seen in `cs35l45.c`.
