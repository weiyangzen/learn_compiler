# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/therm/Kbuild

Source group: `group-001754-42f204e91c77`
Grouped report: `Docs/researches/groups/group-001754-42f204e91c77_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/therm/Kbuild`
- Purpose: build manifest for thermal/fan/clockgating support.
- Important symbols/deps: includes common core files plus chipset-specific therm implementations from NV40 through GP100.
- Integration/risk/study notes: useful map of feature layering: `base/fan/temp/ic` are generic, per-chip files mainly bind sensor/PWM/clkgate behavior.
