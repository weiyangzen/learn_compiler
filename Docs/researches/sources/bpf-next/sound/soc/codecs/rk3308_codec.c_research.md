# Research: sources/bpf-next/sound/soc/codecs/rk3308_codec.c

Source group: `group-004302-1e064384db68`
Grouped report: `Docs/researches/groups/group-004302-1e064384db68_research.md`

## `sources/bpf-next/sound/soc/codecs/rk3308_codec.c`
- Purpose: ASoC driver for Rockchip RK3308 internal codec with up to 8 ADC channels and stereo DAC/headphone/lineout playback.
- Important symbols/config: `struct rk3308_codec_priv`, giant ALSA control table, large DAPM widget/route graph, `rk3308_codec_set_dai_fmt()`, `{adc,dac}_dig_config()`, `rk3308_codec_set_bias_level()`, `rk3308_codec_get_version()`, `rk3308_codec_set_micbias_level()`.
- Dependencies/integration: uses MMIO `regmap`, GRF syscon for chip ID, clocks `hclk/mclk_rx/mclk_tx`, optional reset control, DT property `rockchip,micbias-avdd-percent`, and `rk3308_codec.h` for all register encodings.
- Risks: chip version B is explicitly rejected; master-mode reprogramming deliberately gates ADC digital work to avoid clock glitches, so partial register writes are dangerous; mono/even-channel capture packing is group-based and only enables the first `used_adc_grps`.
- Study notes: comments correct TRM naming mistakes (`ALC`/`AGC` blocks are required even without AGC); initialization fixes undocumented bad reset defaults, especially version C digital gains and HPMIX gain legality.
