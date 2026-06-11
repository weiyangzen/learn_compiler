# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/volt/priv.h

Source group: `group-001754-42f204e91c77`
Grouped report: `Docs/researches/groups/group-001754-42f204e91c77_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/volt/priv.h`
- Purpose: private voltage subsystem declarations.
- Important symbols/deps: `struct nvkm_volt_func`, constructors, GPIO/PWM helper declarations, `gf100_volt_oneinit()`.
- Integration/risk/study notes: outlines the supported backend styles: direct voltage, VID GPIO, PWM, custom `set_id`, and speedo read hooks.
