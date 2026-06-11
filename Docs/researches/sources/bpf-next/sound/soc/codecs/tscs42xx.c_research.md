# Research: sources/bpf-next/sound/soc/codecs/tscs42xx.c

Source group: `group-004324-9d05c456af3b`
Grouped report: `Docs/researches/groups/group-004324-9d05c456af3b_research.md`

## `sources/bpf-next/sound/soc/codecs/tscs42xx.c`
- Purpose: full ASoC driver for Tempo TSCS42xx codecs, with PLL management, coefficient RAM programming, large DSP control surface, and playback/capture DAPM graph.
- Important symbols: `struct tscs42xx`, coefficient RAM helpers (`write_coeff_ram`, `coeff_ram_get/put`, `COEFF_RAM_CTL`), PLL control tables (`struct pll_ctl`, `pll_ctls`, `set_pll_ctl_from_input_freq()`), DAI ops (`tscs42xx_hw_params`, `tscs42xx_set_dai_fmt`, `tscs42xx_set_dai_bclk_ratio`), and `tscs42xx_i2c_probe()`.
- Dependencies/integration: depends on an unseen local header `tscs42xx.h` for register definitions; uses regmap, a selected input clock (`xtal`, `mclk1`, or `mclk2`), extensive ASoC controls including raw byte controls for DSP coefficient RAM, and DAPM supply events to power PLLs and flush coefficient RAM.
- Risks: `set_dai_fmt()` only accepts codec-master/provider mode; `plls_locked()` treats any positive `R_PLLCTL0` read as success instead of checking explicit bits; coefficient writes are serialized but can still fail if PLLs are not locked/synced; supported clock inputs are hardcoded through a lookup table, so unsupported MCLK frequencies fail probe/setup.
- Study notes: the driver preinitializes coefficient RAM cache with normalization bytes, then lazily syncs it when DAC paths come up; sample rate support is split between 44.1k-derived and 48k-derived PLL outputs.
