# Research: sources/bpf-next/sound/soc/codecs/da732x_reg.h

Source group: `group-004285-009cac1a189d`
Grouped report: `Docs/researches/groups/group-004285-009cac1a189d_research.md`

## `sources/bpf-next/sound/soc/codecs/da732x_reg.h`
- Purpose: exhaustive DA732X register and bitfield definition header covering analog blocks, PLL/AIF/DSP routing, EQ/HPF controls, DMA, and power/charge-pump hardware.
- Important symbols: full register map `DA732X_REG_*`; bit definitions for bias, micbias, input muxes, headphone detect, offset calibration comparators, charge pump, PLL/AIF clocks, ADC/DAC enable/mute fields, HPF mode encodings, EQ bands, and DSP DMA control.
- Dependencies/configuration: pure macro header consumed by `da732x.c`.
- Integration role: hardware ABI foundation for the DA732X driver; nearly every control, DAPM widget, and init sequence in `da732x.c` translates directly through this file.
- Risks: very dense and typo-prone; there are visible comment/address inconsistencies and some reused register descriptions that require checking actual macro values rather than comments. Because many fields are encoded as literal bit patterns, mixing masks and pre-shifted values is an easy maintenance hazard.
- Study notes: indispensable when reviewing `da732x_set_bias_level()`, calibration routines, and DAI configuration. The HPF/EQ sections are especially useful for understanding how custom ALSA controls map onto packed multi-bit analog/digital control registers.
