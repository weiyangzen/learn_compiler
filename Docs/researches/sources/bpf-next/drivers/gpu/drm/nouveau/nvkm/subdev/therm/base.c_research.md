# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/therm/base.c

Source group: `group-001754-42f204e91c77`
Grouped report: `Docs/researches/groups/group-001754-42f204e91c77_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/therm/base.c`
- Purpose: generic thermal control core covering temperature queries, automatic fan policy, clockgating lifecycle, suspend/resume, and subdev plumbing.
- Important symbols/deps: `nvkm_therm_update()`, `nvkm_therm_fan_mode()`, `nvkm_therm_attr_get/set()`, `nvkm_therm_ctor/new_()`; depends on `timer`, `pmu`, and function hooks in `struct nvkm_therm_func`.
- Integration/risk/study notes: this is the central policy engine; chip files mostly supply sensor/PWM/alarm implementations. Locking spans spinlocks plus timer alarms, and auto fan mode is blocked when PMU firmware controls fans on Fermi.
