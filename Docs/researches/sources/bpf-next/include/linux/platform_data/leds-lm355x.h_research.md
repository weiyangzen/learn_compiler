# Research: sources/bpf-next/include/linux/platform_data/leds-lm355x.h

Source group: `group-003801-0ac0f18c240f`
Grouped report: `Docs/researches/groups/group-003801-0ac0f18c240f_research.md`

## `sources/bpf-next/include/linux/platform_data/leds-lm355x.h`
Purpose: platform constants for LM3554/LM3556 flash LED drivers. Key symbols: driver names, pin-control enums for strobe/torch/tx/ntc/pass mode, and `struct lm355x_platform_data`. Integration role is encoding board wiring of multifunction pins into register-value-like enums. Risks/study: enum values differ between LM3554 and LM3556, so mixing chip variants would misconfigure pins.
