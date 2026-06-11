# Research: sources/bpf-next/sound/soc/codecs/tlv320aic26.c

Source group: `group-004323-7ce940f9dab6`
Grouped report: `Docs/researches/groups/group-004323-7ce940f9dab6_research.md`

## `sources/bpf-next/sound/soc/codecs/tlv320aic26.c`
- Purpose: SPI-only ASoC driver for TI `TLV320AIC26`, with PLL-based clock setup, basic playback/capture controls, simple DAPM, and a sysfs-triggered keyclick debug hook.
- Important symbols/config: `aic26_hw_params()` computes PLL J/D values from `mclk` and selected `fsref`; `aic26_set_fmt()` chooses master/slave and serial format; mixer controls include DAC/ADC gain and keyclick fields; probe resets/powers the codec and creates a `keyclick` sysfs attribute.
- Dependencies/integration: depends on `tlv320aic26.h`, SPI regmap, one full-duplex DAI, and the component-level sysfs attribute for debugging.
- Risks/study notes: `keyclick_store()` uses `update_bits(..., 0x8000, 0x800)`, which does not overlap the mask and looks like a likely trigger bug; `aic26_probe()` hardcodes master mode before later DAI reconfiguration; no regcache policy or explicit remove-time cleanup beyond device lifetime management is present.
