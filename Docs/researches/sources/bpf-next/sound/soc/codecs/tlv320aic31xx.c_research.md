# Research: sources/bpf-next/sound/soc/codecs/tlv320aic31xx.c

Source group: `group-004323-7ce940f9dab6`
Grouped report: `Docs/researches/groups/group-004323-7ce940f9dab6_research.md`

## `sources/bpf-next/sound/soc/codecs/tlv320aic31xx.c`
- Purpose: large multi-variant ASoC driver for TI `AIC31xx/DAC31xx` codecs, covering regulators, reset, IRQ/jack detection, PLL/clock-tree programming, dynamic DAPM topology by variant, and optional DAC3100 coefficient firmware loading.
- Important symbols/config: paged regmap with writable/volatile filters; variant flags in `codec_type` drive extra controls/widgets; `aic31xx_divs[]` is the clocking core; `aic31xx_setup_pll()` selects divider lines and computes BCLK divider; `aic31xx_clock_master_routes()` dynamically adds DAPM routes needed when the codec is I2S clock master; `tlv320dac3100_fw_load()` expects a fixed 153-byte coefficient blob.
- Dependencies/integration: depends on `tlv320aic31xx.h`, regulator bulk APIs, optional reset GPIO, IRQ/jack framework, firmware loader, OF/ACPI/I2C IDs, and two DAI layouts (DAC-only vs ADC+DAC variants).
- Risks/study notes: runtime behavior depends heavily on supplies and regcache state transitions; if PLL input is BCLK, `sysclk` is recomputed as `rate * width * channels`, which ignores wider TDM slot layouts; inexact bitclock generation is only warned about, not rejected; the IRQ path logs/report states but assumes register reads are sufficient to clear sticky conditions; DAC3100 coefficient loading is optional and silent fallback changes DSP behavior materially.
