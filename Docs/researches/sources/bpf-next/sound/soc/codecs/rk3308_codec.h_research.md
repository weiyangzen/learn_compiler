# Research: sources/bpf-next/sound/soc/codecs/rk3308_codec.h

Source group: `group-004302-1e064384db68`
Grouped report: `Docs/researches/groups/group-004302-1e064384db68_research.md`

## `sources/bpf-next/sound/soc/codecs/rk3308_codec.h`
- Purpose: full RK3308 register/bitfield catalog for ADC digital, ALC, ADC analog, DAC digital, and DAC analog blocks.
- Important symbols/config: group-address macros like `RK3308_ADC_{DIG,ANA}_OFFSET(ch)`, DAI format/polarity/word-length masks, analog enable bits, gain/micbias constants, and version-C-specific digital gain defaults.
- Dependencies/integration: consumed directly by `rk3308_codec.c`; establishes the hardware-facing ABI for all regmap operations.
- Risks: several macros in the ALC section reference `RK3308_ALC_CTRL_GEN_SFT`, which is not defined in this header while `RK3308_CTRL_GEN_SFT` is; that is harmless only if unused, but it is a latent compile/maintenance trap.
- Study notes: the header documents grouping semantics clearly: each ADC group controls a stereo pair, which explains the driver’s repeated `grp` loops and channel-count restrictions.
