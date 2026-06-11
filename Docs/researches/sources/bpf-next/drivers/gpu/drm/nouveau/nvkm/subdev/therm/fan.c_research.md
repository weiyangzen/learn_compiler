# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/therm/fan.c

Source group: `group-001754-42f204e91c77`
Grouped report: `Docs/researches/groups/group-001754-42f204e91c77_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/therm/fan.c`
- Purpose: generic fan speed smoothing, tachometer fallback sensing, BIOS policy parsing, and fan backend selection.
- Important symbols/deps: `nvkm_fan_update()`, `nvkm_therm_fan_*`, `nvkm_therm_fan_ctor()`; depends on BIOS fan tables, GPIO, timer alarms, and backend creators `fanpwm/fantog/fannil`.
- Integration/risk/study notes: fan updates are intentionally gradual unless immediate; this drives user-visible acoustics. Tach fallback busy-waits GPIO transitions and may be imprecise at edge RPM ranges.
