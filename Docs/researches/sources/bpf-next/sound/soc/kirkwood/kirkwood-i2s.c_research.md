# Research: sources/bpf-next/sound/soc/kirkwood/kirkwood-i2s.c

Source group: `group-004363-199f35d3c822`
Grouped report: `Docs/researches/groups/group-004363-199f35d3c822_research.md`

## `sources/bpf-next/sound/soc/kirkwood/kirkwood-i2s.c`
Purpose: CPU DAI driver for Kirkwood/Dove/Armada audio, covering I2S/SPDIF format, internal DCO or external-clock rate programming, and Armada 38x-specific PLL quirks.

Important symbols/configuration: `armada_38x_i2s_init_quirk()` and `armada_38x_set_pll()` handle Armada 38x extras; `kirkwood_i2s_set_fmt()`, `kirkwood_i2s_hw_params()`, and stream-specific trigger helpers program controller registers; DAI tables `kirkwood_i2s_dai[]` and `kirkwood_i2s_dai_extclk[]` expose fixed-rate vs continuous-rate capability depending on external clock presence. `kirkwood_i2s_dev_probe()` assembles the private state and registers the component plus two DAIs.

Dependencies/integration: shares `struct kirkwood_dma_data` and register definitions with `kirkwood-dma.c`/`kirkwood.h`, uses OF/platform data, clocks, and ASoC registration. The paired PCM component is `kirkwood_soc_component`.

Risks/study notes: playback and record control registers are mutated separately, but sample size must remain consistent across I2S and play/rec control blocks. Probe may enable an external clock permanently until remove. The `kirkwood_i2s_init()` “magic” write to `0x1200` is undocumented here and likely hardware bring-up sequencing.
