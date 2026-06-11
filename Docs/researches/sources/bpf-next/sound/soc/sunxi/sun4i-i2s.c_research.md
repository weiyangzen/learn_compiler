# Research: sources/bpf-next/sound/soc/sunxi/sun4i-i2s.c

Source group: `group-004395-b9ef5f9504aa`
Grouped report: `Docs/researches/groups/group-004395-b9ef5f9504aa_research.md`

## `sources/bpf-next/sound/soc/sunxi/sun4i-i2s.c`
Purpose: multi-variant Allwinner I2S/TDM controller driver handling PCM DMA, clock divider programming, DAI format negotiation, channel/slot mapping, and runtime PM.

Important symbols/configuration: `struct sun4i_i2s_quirks` is the core abstraction layer: it supplies register layout, supported PCM formats, divider tables, field definitions, and callbacks for format/channel programming. `struct sun4i_i2s` stores clocks, regmap, reset, negotiated format/mclk/slots, DMA params, and regmap fields. `sun4i_i2s_set_clk_rate()` picks parent module clock rates and divider values based on sample rate, requested MCLK, slots, and slot width. Variant callbacks (`sun4i_i2s_set_chan_cfg`, `sun8i_i2s_set_chan_cfg`, `sun50i_h6_i2s_set_chan_cfg`; plus corresponding `set_soc_fmt` implementations) encode the major register-model differences across generations.

Dependencies: ALSA SoC, DMAEngine PCM, regmap, clocks, reset, OF/platform matching, runtime PM. The code expects a DT-provided bus clock (`apb`) and module clock (`mod`).

Integration role: registers a generic CPU DAI named by the matched device, with symmetric playback/capture capabilities and SoC-specific format constraints. It is the Sunxi digital serial-audio interface block used by external codecs or internal codec links.

Risks: clock programming is strict; unsupported MCLK oversample ratios, BCLK divisors, or slot widths fail hard. The driver stores `mclk_freq`, `slots`, and `slot_width` from prior DAI calls, so machine-driver ordering matters. `irq = platform_get_irq()` is fetched in probe but never used afterward in the visible code, suggesting either dead scaffolding or missing interrupt handling. Some variants advertise up to 8 channels, but the register programming paths are still specialized per generation and easy to misconfigure.

Study notes: the file is best understood as a variant table plus small generic core. The `quirks` entries at the bottom are the map for supported SoCs; each one selects divider tables, field positions, and channel-config logic. The H6/R329 paths are notably more TDM-oriented than the older A10/A31 code.
