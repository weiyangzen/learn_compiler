# Research: sources/bpf-next/sound/soc/codecs/tlv320aic31xx.h

Source group: `group-004323-7ce940f9dab6`
Grouped report: `Docs/researches/groups/group-004323-7ce940f9dab6_research.md`

## `sources/bpf-next/sound/soc/codecs/tlv320aic31xx.h`
- Purpose: common register, bitfield, and variant-definition header for the AIC31xx/DAC31xx family.
- Important symbols/config: declares supported PCM formats/rates, variant feature bits (`AIC31XX_STEREO_CLASS_D_BIT`, `AIC31XX_MINIDSP_BIT`, `DAC31XX_BIT`), `enum aic31xx_type`, `struct aic31xx_pdata`, paged register macros, clock-source selectors, power/status bits, interrupt flags, jack-detect fields, and output common-mode voltage encodings.
- Dependencies/integration: used pervasively by `tlv320aic31xx.c` for regmap layout, DAI setup, IRQ decoding, headset reporting, and variant selection.
- Risks/study notes: this header is effectively the family ABI contract; feature-flag composition and paged register numbering directly control which widgets/controls/routes exist at runtime.
