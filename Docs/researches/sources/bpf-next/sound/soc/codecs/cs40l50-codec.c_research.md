# Research: sources/bpf-next/sound/soc/codecs/cs40l50-codec.c

Source group: `group-004277-a20d43f73811`
Grouped report: `Docs/researches/groups/group-004277-a20d43f73811_research.md`

## `sources/bpf-next/sound/soc/codecs/cs40l50-codec.c`
- Purpose: ASoC codec front-end for the CS40L50 haptics device, focused on ASP playback configuration and PLL clock-source switching rather than full audio codec functionality.
- Important symbols/config: `struct cs40l50_codec` stores `daifmt`, `bclk_ratio`, and sample `rate`; `cs40l50_pll_cfg[]` maps supported external clock frequencies to PLL config IDs; DAPM supply `"ASP PLL"` triggers `cs40l50_clk_en()` to stop playback, start I2S, and switch refclk.
- Dependencies: MFD parent `struct cs40l50`, regmap, ASoC component/DAI APIs, and external DSP command helpers `cs40l50_dsp_write()` plus command IDs like `CS40L50_STOP_PLAYBACK`.
- Integration role: registered as a child platform codec component, using the parent device’s regmap. It configures serial audio ingress for haptic waveform playback.
- Risks: `cs40l50_swap_ext_clk()` depends on `bclk_ratio * rate` being in the small PLL table; unsupported clock or format combinations fail at runtime. `hw_params()` accumulates width bits into `codec->daifmt`, so repeated calls rely on `regmap_update_bits()` masking away stale width fields.
- Study notes: only I2S slave mode is supported here; no capture path, no DAPM power widgets beyond the PLL supply, and default BCLK ratio is hard-coded to 32 until the machine driver overrides it.
