# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/therm/fanpwm.c

Source group: `group-001754-42f204e91c77`
Grouped report: `Docs/researches/groups/group-001754-42f204e91c77_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/therm/fanpwm.c`
- Purpose: PWM-based fan backend using therm PWM hooks and BIOS PWM metadata.
- Important symbols/deps: `struct nvkm_fanpwm`, `nvkm_fanpwm_get/set/create()`; depends on therm `pwm_get/pwm_set/pwm_ctrl/pwm_clock`, GPIO polarity, BIOS fan type.
- Integration/risk/study notes: polarity inversion differs by card generation and GPIO flags. Creation intentionally refuses unsupported hardware or toggle-only BIOS descriptions.
