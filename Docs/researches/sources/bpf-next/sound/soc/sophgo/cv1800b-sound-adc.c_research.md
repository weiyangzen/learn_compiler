# Research: sources/bpf-next/sound/soc/sophgo/cv1800b-sound-adc.c

Source group: `group-004393-3400a550854f`
Grouped report: `Docs/researches/groups/group-004393-3400a550854f_research.md`

## `sources/bpf-next/sound/soc/sophgo/cv1800b-sound-adc.c`
- Purpose: internal ADC codec driver for CV1800B/SG2002, exposing a capture DAI and a custom capture-volume control.
- Important symbols/config: fixed to 48 kHz, 16-bit, up to 2 channels; `cv1800b_adc_setbclk_div()` derives `REG_RXADC_SCK_DIV` from machine-provided `mclk_rate`; `cv1800b_gains[]` maps user indices to hardware bit patterns in `CV1800B_RXADC_ANA0`.
- Dependencies/integration/risks: depends on MMIO resource mapping and a machine driver calling `.set_sysclk()` before `.hw_params()`. Visible risks: magic register values such as `REG_RXADC_DLYEN = 0x19` and fixed `DECIMATION_64` are vendor-derived, not computed; supported sample-rate/format set is extremely narrow.
