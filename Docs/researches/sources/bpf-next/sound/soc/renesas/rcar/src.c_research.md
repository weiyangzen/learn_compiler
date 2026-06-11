# Research: sources/bpf-next/sound/soc/renesas/rcar/src.c

Source group: `group-004380-aeb4cb305e74`
Grouped report: `Docs/researches/groups/group-004380-aeb4cb305e74_research.md`

## `sources/bpf-next/sound/soc/renesas/rcar/src.c`
- Purpose: Sampling Rate Converter block with async conversion, synchronous runtime-retunable conversion, DMA hookup, IRQ/XRUN handling, and SRC-specific ALSA controls.
- Important symbols/config: `rsnd_src_get_rate()` mediates “in” vs “out” rates depending on playback/capture direction; `rsnd_src_init_convert_rate()` programs route/busif/BSDSR/BSISR/timing tables and calls ADG timesel setup; `rsnd_src_set_convert_rate()` supports live synchronous-rate stepping within 1% increments; PCM controls expose `SRC Out/In Rate Switch` and `SRC Out/In Rate`.
- Dependencies/integration/risks: depends on ADG timing, DMA attach, SCU IRQs, channel helpers, and FE/BE conversion data set in `core.c`. Risks: many hardware-specific tables by SRC ID/channel/ratio, partial per-unit limits, workaround paths that mask overflow in sync mode, and DT probe requiring valid IRQ even though comments say non-DT IRQ is unsupported.
