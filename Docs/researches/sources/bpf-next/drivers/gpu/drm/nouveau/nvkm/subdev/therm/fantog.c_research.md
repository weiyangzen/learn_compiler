# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/therm/fantog.c

Source group: `group-001754-42f204e91c77`
Grouped report: `Docs/researches/groups/group-001754-42f204e91c77_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/therm/fantog.c`
- Purpose: GPIO toggle-based fan backend for hardware lacking native PWM.
- Important symbols/deps: `struct nvkm_fantog`, `nvkm_fantog_update()`, alarm-driven duty emulation, optional disabling of hardware PWM first.
- Integration/risk/study notes: emulates PWM in software at a fixed 10 Hz period, so timing jitter or delayed alarms directly affect effective duty cycle and acoustic behavior.
