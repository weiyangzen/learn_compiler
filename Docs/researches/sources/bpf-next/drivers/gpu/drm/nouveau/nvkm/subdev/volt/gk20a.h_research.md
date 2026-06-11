# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/volt/gk20a.h

Source group: `group-001754-42f204e91c77`
Grouped report: `Docs/researches/groups/group-001754-42f204e91c77_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/volt/gk20a.h`
- Purpose: shared Tegra voltage data structures and constructor declaration.
- Important symbols/deps: `struct cvb_coef`, `struct gk20a_volt { base, regulator *vdd }`, `gk20a_volt_ctor()`.
- Integration/risk/study notes: header exists to let GM20B reuse GK20A regulator/CVB infrastructure with different coefficient tables.
