# Research: sources/bpf-next/sound/soc/pxa/spitz.c

Source group: `group-004376-fcd36f378c40`
Grouped report: `Docs/researches/groups/group-004376-fcd36f378c40_research.md`

## `sources/bpf-next/sound/soc/pxa/spitz.c`
Purpose: Machine driver for Sharp Zaurus Spitz/Borzoi/Akita, wiring PXA I2S to a WM8750 codec plus board GPIO-controlled jack/speaker behavior. Important symbols: `spitz_ext_control()` drives DAPM pins and mute/mic-bias GPIOs based on user-selected jack/speaker enums; `spitz_hw_params()` selects 12.288 MHz vs 11.2896 MHz codec sysclk by sample-rate family and sets CPU sysclk input; DAPM widgets/routes model headphone, headset, line, mic, and speaker paths. Dependencies: WM8750 codec driver, `pxa2xx-i2s`, GPIO descriptors, and standard ASoC machine-driver facilities. Integration role: static single-link card `"Spitz"` with user controls for jack and speaker function. Risks/study notes: board state is held in file-scope globals, and correct audio routing depends on software-maintained jack mode rather than hardware detection.
