# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/volt/gk20a.c

Source group: `group-001754-42f204e91c77`
Grouped report: `Docs/researches/groups/group-001754-42f204e91c77_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/volt/gk20a.c`
- Purpose: Tegra GK20A voltage backend using regulator APIs and CVB coefficient tables instead of MMIO/GPIO VID control.
- Important symbols/deps: `gk20a_cvb_coef[]`, CVB helper math, `gk20a_volt_vid_get/set()`, `gk20a_volt_set_id()`, `gk20a_volt_ctor/new()`.
- Integration/risk/study notes: voltage table entries are synthesized from GPU speedo and CVB coefficients at construction time. This is a fundamentally different integration path from desktop GPUs: Linux regulator instead of direct hardware VID lines.
