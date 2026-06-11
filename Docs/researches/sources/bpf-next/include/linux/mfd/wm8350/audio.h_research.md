# Research: sources/bpf-next/include/linux/mfd/wm8350/audio.h

Source group: `group-003782-607965c07fc6`
Grouped report: `Docs/researches/groups/group-003782-607965c07fc6_research.md`

## `sources/bpf-next/include/linux/mfd/wm8350/audio.h`
- Purpose: audio/codec register map, bit definitions, IRQ IDs, clock-divider enums, and platform-data structs for the WM8350 PMIC audio block.
- Important symbols: register addresses for clocking, FLL, DAC/ADC, mixers, outputs, AIF, and jack detect; field macros for clock selection/division, volume/update bits, mixer routing, audio interface formatting, and jack status; platform structs `wm8350_audio_platform_data` and `wm8350_codec`.
- Important configuration: exposes a full codec bring-up surface including VMID/current tuning, FLL source/dividers, ADC/DAC clocking, LRCLK/BCLK formatting, mixer topology, anti-pop behavior, and audio-related IRQs (`WM8350_IRQ_CODEC_*`).
- Dependencies/integration: includes `<linux/platform_device.h>` and is pulled into `wm8350/core.h`; platform data is board-specific and affects analogue startup/shutdown sequencing and bias behavior.
- Risks: the header contains duplicate macro names like `WM8350_DAC_VU`, `WM8350_ADC_VU`, `WM8350_IN_VU`, `WM8350_OUT1_VU` reused across registers, which is convenient but loses register locality; many field values are pre-shifted while others are raw enums, so call sites must know which form each macro uses.
- Study notes: this file mixes low-level codec register ABI with board tuning policy; for code reading, separate clock/AIF setup, analogue path power-up, and mixer routing as three distinct concerns.
