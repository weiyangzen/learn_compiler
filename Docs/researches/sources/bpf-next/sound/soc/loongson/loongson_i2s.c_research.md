# Research: sources/bpf-next/sound/soc/loongson/loongson_i2s.c

Source group: `group-004363-199f35d3c822`
Grouped report: `Docs/researches/groups/group-004363-199f35d3c822_research.md`

## `sources/bpf-next/sound/soc/loongson/loongson_i2s.c`
Purpose: shared Loongson I2S CPU-DAI logic used by both PCI and platform transport drivers.

Important symbols/configuration: core callbacks `loongson_i2s_trigger()`, `loongson_i2s_hw_params()`, `loongson_i2s_set_dai_sysclk()`, `loongson_i2s_set_fmt()`, and clock-ready polling helpers `loongson_i2s_enable_mclk()/enable_bclk()`. `loongson_i2s_dai` is exported, as are PM callbacks `loongson_i2s_pm`.

Dependencies/integration: expects `struct loongson_i2s` to be initialized by `loongson_i2s_pci.c` or `loongson_i2s_plat.c`, including `regmap`, `clk_rate`, revision ID, and embedded DMA data. Uses regcache-only suspend/resume rather than explicit hardware reinit.

Risks/study notes: `hw_params()` has revision-specific register packing, including fractional MCLK ratio programming only for rev 1. `set_fmt()` only accepts `I2S` and `RIGHT_J`; other formats are rejected. Enabling MCLK/BCLK mostly warns on timeout rather than failing, so later stream issues may be deferred.
