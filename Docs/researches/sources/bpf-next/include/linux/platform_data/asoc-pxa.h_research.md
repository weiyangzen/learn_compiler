# Research: sources/bpf-next/include/linux/platform_data/asoc-pxa.h

Source group: `group-003799-402119aa2ed6`
Grouped report: `Docs/researches/groups/group-003799-402119aa2ed6_research.md`

## `sources/bpf-next/include/linux/platform_data/asoc-pxa.h`
PXA ASoC/AC97 board-ops API. `pxa2xx_audio_ops_t` supplies PCM lifecycle callbacks, a private pointer, a potentially special-case `reset_gpio`, and per-codec platform-data slots; helpers expose `pxa_set_ac97_info()` and `pxa27x_configure_ac97reset()`. Study note: comments document a silicon-bug workaround on PXA27x, so `reset_gpio` is not generic configuration but a platform quirk path.
