# Research: sources/bpf-next/sound/soc/samsung/smdk_wm8994.c

Source group: `group-004382-9736b41d1cac`
Grouped report: `Docs/researches/groups/group-004382-9736b41d1cac_research.md`

## `sources/bpf-next/sound/soc/samsung/smdk_wm8994.c`
Purpose: SMDK machine driver for Samsung I2S plus WM8994, including primary and secondary FIFO playback links. Key symbols: `smdk_hw_params()`, `smdk_wm8994_init_paiftx()`, `smdk_dai[]`, and OF parsing of `samsung,i2s-controller`. Dependencies/integration: programs WM8994 FLL1/sysclk from a fixed board crystal, binds to `samsung-i2s.0` / `samsung-i2s-sec`, and disables unused codec pins in DAPM init. Risks/study notes: DT handling only updates the first link’s CPU/platform phandle in the visible code, so secondary-link configuration depends on static names remaining valid.
