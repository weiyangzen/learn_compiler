# Research: sources/bpf-next/sound/soc/meson/g12a-tohdmitx.c

Source group: `group-004376-fcd36f378c40`
Grouped report: `Docs/researches/groups/group-004376-fcd36f378c40_research.md`

## `sources/bpf-next/sound/soc/meson/g12a-tohdmitx.c`
Purpose: Control/glue codec for routing either I2S or SPDIF sources into the HDMI transmitter on G12A. Important symbols: separate mux put handlers for I2S and SPDIF update correlated DAT/LRCLK/BCLK or SPDIF/clock fields atomically while forcing DAPM disconnect/reconnect; DAI table exposes multiple I2S/SPDIF playback inputs and matching capture outputs with different format/channel caps. Dependencies: `meson-codec-glue` for input probing and output startup, `regmap`, reset/ioremap helpers, and DT binding IDs. Integration role: sits between LPASS/TDM-style sources and HDMI TX, with DAPM widgets gating I2S and SPDIF output enable on the same `CTRL0_ENABLE_SHIFT` bit. Risks/study notes: only one shared enable bit appears to back both I2S and SPDIF switches, so concurrent routing semantics need careful validation; source selection tightly couples data and clock selection.
