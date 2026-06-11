# Research: sources/bpf-next/sound/soc/mediatek/mt7986/mt7986-afe-pcm.c

Source group: `group-004364-e7a2eb27c9ba`
Grouped report: `Docs/researches/groups/group-004364-e7a2eb27c9ba_research.md`

## `sources/bpf-next/sound/soc/mediatek/mt7986/mt7986-afe-pcm.c`
Core MT7986 AFE platform driver with rate transforms, FE memif DAIs, memif DAPM graph, memif/IRQ tables, regmap volatility policy, bulk clock init, runtime PM, IRQ handler, and sub-DAI aggregation. Important details are the MMIO regmap path with a temporary `pm_runtime_bypass_reg_ctl` to allow default-value reads while clocks are forced on, the `clk_bulk_*`-based clock model, and `memif_data[]` entries that include 64-bit buffer address MSB registers and alignment/pbuf fields. Dependencies are `mt7986-reg.h`, common FE helpers, and `mt7986_dai_etdm_register()`. Risks: runtime suspend intentionally clears IRQ status “twice intended” but only issues one write; rate transform defaults to 48 kHz on invalid input; correct operation depends on the volatile-reg list matching hardware auto-updating registers.
