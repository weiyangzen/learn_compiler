# Research: sources/bpf-next/sound/soc/renesas/migor.c

Source group: `group-004379-9189ecc6a014`
Grouped report: `Docs/researches/groups/group-004379-9189ecc6a014_research.md`

## `sources/bpf-next/sound/soc/renesas/migor.c`
- Purpose: board-level ASoC driver for the SH7722 Migo-R using WM8978 and SIU.
- Key symbols: custom external clock model `siumckb_clk` whose rate tracks `codec_freq`; `migor_hw_params()` programs WM8978 PLL/opclk, updates the synthetic clock, then sets SIU CPU DAI sysclk; `migor_hw_free()` reference-counts shutdown.
- Integration: statically defines one DAI link (`wm8978`), DAPM widgets/routes for headphone and microphones, and creates a legacy `"soc-audio"` platform device in module init.
- Dependencies: old SuperH clock framework (`clk_register`, `clkdev_create`), WM8978 codec constants, SIU CPU DAI name `"siu-pcm-audio"`.
- Risks / study notes: this is older board-file style code rather than DT/probe-driven design; global `use_count` and `codec_freq` make it effectively singleton.
