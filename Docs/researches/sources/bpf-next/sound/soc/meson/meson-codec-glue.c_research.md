# Research: sources/bpf-next/sound/soc/meson/meson-codec-glue.c

Source group: `group-004376-fcd36f378c40`
Grouped report: `Docs/researches/groups/group-004376-fcd36f378c40_research.md`

## `sources/bpf-next/sound/soc/meson/meson-codec-glue.c`
Purpose: Helper library for codec-to-codec Meson glue devices that need to propagate upstream stream params and DAI format to downstream links. Important symbols: recursive `meson_codec_glue_get_input()` / `meson_codec_glue_output_get_input_data()` traverse same-component DAPM graphs to find the originating input DAI; input helpers store `params` and `fmt` into per-DAI `meson_codec_glue_input`; `meson_codec_glue_output_startup()` replaces `c2c_params` and pushes the captured DAI format into the runtime. Dependencies: ASoC DAPM/DMA-data APIs and `meson-codec-glue.h`. Integration role: reused by `g12a-toacodec.c` and `g12a-tohdmitx.c` to avoid duplicating topology walking and parameter forwarding. Risks/study notes: output startup requires `rtd->dai_link->c2c_params` to already exist and warns otherwise; traversal intentionally ignores cross-component edges, so topology changes can break discovery.
