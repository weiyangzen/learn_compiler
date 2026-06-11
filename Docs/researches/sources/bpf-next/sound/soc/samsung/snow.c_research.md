# Research: sources/bpf-next/sound/soc/samsung/snow.c

Source group: `group-004382-9736b41d1cac`
Grouped report: `Docs/researches/groups/group-004382-9736b41d1cac_research.md`

## `sources/bpf-next/sound/soc/samsung/snow.c`
Purpose: Snow board machine driver for Samsung I2S with codec configuration chosen from DT, plus optional HDMI-era multi-codec binding. Key symbols: `struct snow_priv`, `snow_card_hw_params()`, `snow_late_probe()`, and dynamic population of `priv->dai_link`. Dependencies/integration: uses DT child nodes `cpu`/`codec` for new bindings or legacy `samsung,i2s-controller` / `samsung,audio-codec`; programs I2S bus clock based on sample rate/bit width and sets codec MCLK to `FIN_PLL_RATE`. Risks/study notes: clock-search logic accepts PLL mismatches within `<= 2`; mixed old/new DT binding support makes probe path branchy and cleanup asymmetric.
