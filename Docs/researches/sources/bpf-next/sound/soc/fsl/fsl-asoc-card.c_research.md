# Research: sources/bpf-next/sound/soc/fsl/fsl-asoc-card.c

Source group: `group-004352-527924e877a5`
Grouped report: `Docs/researches/groups/group-004352-527924e877a5_research.md`

## `sources/bpf-next/sound/soc/fsl/fsl-asoc-card.c`
- Purpose: machine/card driver that binds an i.MX/Freescale CPU DAI, one or two codecs, and optional ASRC into an ASoC card. It handles DT parsing, DAI link construction, DAPM routes/widgets, clocking, AUDMUX setup, and jack detection.
- Important symbols: `struct fsl_asoc_card_priv` is the central state object; `codec_priv` and `cpu_priv` carry per-codec and CPU clock/TDM configuration; `fsl_asoc_card_hw_params()` programs CPU sysclk/TDM slots and codec PLL/FLL; `be_hw_params_fixup()` forces ASRC backend rate/format; `fsl_asoc_card_probe()` contains the compatibility-specific policy table.
- Configuration surface: DT phandles `audio-cpu`, `audio-codec`, `audio-asrc`; optional `mux-int-port`/`mux-ext-port`, `model`, `audio-routing`, `mclk-id`, `hp-det-gpios`, `mic-det-gpios`; ASRC expects `fsl,asrc-rate` and either `fsl,asrc-format` or legacy `fsl,asrc-width`.
- Dependencies: ASoC core, simple-card jack helpers, AUDMUX (`imx-audmux.h`), CPU drivers such as SSI/ESAI/SAI/SPDIF, and many codec headers for codec-specific clock IDs. It integrates with `fsl_asrc.c` through DPCM FE/BE links and the `"ASRC-Playback"` / `"ASRC-Capture"` stream names.
- Integration role: top-level composition layer for the Freescale audio stack. It translates board DT into `snd_soc_dai_link` topology, selecting direct link vs 3-link DPCM+ASRC and trimming DAPM routes when ASRC is absent.
- Risks: large compatibility switch is fragile and embeds policy per codec/board; old/new DT binding support increases branching complexity; `clk_prepare_enable(codec_priv->mclk)` in late probe has no matching disable in this file; SPDIF old-binding path relies on dummy codec naming and removes DAPM routes entirely.
- Study notes: focus on how `priv->dai_fmt` is seeded from hardcoded defaults then overridden by DT clock-provider phandles, and on how ASRC presence changes `card.num_links` from 1 to 3.
