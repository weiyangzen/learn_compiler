# Research: sources/bpf-next/sound/soc/codecs/tlv320aic23.c

Source group: `group-004323-7ce940f9dab6`
Grouped report: `Docs/researches/groups/group-004323-7ce940f9dab6_research.md`

## `sources/bpf-next/sound/soc/codecs/tlv320aic23.c`
- Purpose: common ASoC codec implementation for TI `TLV320AIC23`, including regmap defaults, mixer controls, DAPM graph, sample-rate synthesis, DAI formatting, and shared probe entrypoints for I2C/SPI frontends.
- Important symbols/config: exported `tlv320aic23_regmap`; custom sidetone control conversion in `snd_soc_tlv320aic23_{get,put}_volsw()`; `find_rate()`/`set_sample_rate_control()` derive register programming from `mclk`, desired ADC rate, and desired DAC rate; `struct aic23` stores separate requested ADC/DAC rates to reconcile duplex usage.
- Dependencies/integration: consumed by both transport wrappers via `tlv320aic23_probe()`; uses one full-duplex stereo DAI, standard ASoC bias management, and regcache resume sync.
- Risks/study notes: rate programming tolerates approximate matches and couples capture/playback rate decisions through cached `requested_adc/requested_dac`; `set_dai_fmt()` handles format/master mode but not inversion variants; component probe writes several live defaults immediately, including `ACTIVE=1`, so startup state is not “fully idle”.
