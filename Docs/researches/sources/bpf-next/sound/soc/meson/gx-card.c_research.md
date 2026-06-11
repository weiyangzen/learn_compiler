# Research: sources/bpf-next/sound/soc/meson/gx-card.c

Source group: `group-004376-fcd36f378c40`
Grouped report: `Docs/researches/groups/group-004376-fcd36f378c40_research.md`

## `sources/bpf-next/sound/soc/meson/gx-card.c`
Purpose: Machine driver entry for generic Amlogic GX sound cards, building FE/BE DAI links from DT using shared Meson card utilities. Important symbols: `gx_card_add_link()` classifies CPUs by compatible/name substring into frontend FIFOs, codec-control links, or standard backends; `gx_card_parse_i2s()` stores per-link `mclk-fs` and installs `gx_card_i2s_be_ops`; `codec_params` provides default codec-to-codec constraints. Dependencies: `meson-card.h` utilities, DT parsing, and ASoC link structures. Integration role: match data hands `meson_card_probe()` a GX-specific `add_link` callback, so this file mainly encodes link taxonomy and I2S sysclk policy. Risks/study notes: CPU identification relies on string matching against DAI names such as `"FIFO"`, `"CODEC CTRL"`, and `"I2S Encoder"`, which is simple but brittle if naming changes.
