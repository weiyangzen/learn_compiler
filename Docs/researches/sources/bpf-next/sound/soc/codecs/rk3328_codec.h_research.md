# Research: sources/bpf-next/sound/soc/codecs/rk3328_codec.h

Source group: `group-004302-1e064384db68`
Grouped report: `Docs/researches/groups/group-004302-1e064384db68_research.md`

## `sources/bpf-next/sound/soc/codecs/rk3328_codec.h`
- Purpose: RK3328 codec register map and bit definitions for reset, DAC init, precharge, power, HPMIX, output, and gain control.
- Important symbols/config: register offsets (`CODEC_RESET`..`HPOUT_POP_CTRL`), DAC serial format bits, charge/current masks, DAC/HPMIX/HPOUT enable and mute states, `struct rk3328_reg_msk_val`, and DAI id `RK3328_HIFI`.
- Dependencies/integration: used exclusively by `rk3328_codec.c` to express the power-up/power-down tables and DAI register programming.
- Risks: header is DAC-centric; there are no visible ADC/capture register definitions here, matching the implementation gap in `rk3328_codec.c`.
- Study notes: the register values are pre-shifted constants, so driver code mostly does `regmap_update_bits(..., mask, value)` without extra `FIELD_PREP`.
