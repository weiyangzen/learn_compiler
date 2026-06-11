# Research: sources/bpf-next/include/linux/platform_data/lm3630a_bl.h

Source group: `group-003801-0ac0f18c240f`
Grouped report: `Docs/researches/groups/group-003801-0ac0f18c240f_research.md`

## `sources/bpf-next/include/linux/platform_data/lm3630a_bl.h`
Purpose: LM3630A backlight platform configuration. Key symbols: device name, PWM and LEDA/LEDB control enums, `LM3630A_MAX_BRIGHTNESS`, and `struct lm3630a_platform_data` with labels, initial/max brightness, and PWM period/control. Integration role is static board policy for dual-bank backlight control. Risks/study: comments document valid brightness ranges but the header does not enforce them.
