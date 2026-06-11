# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/vfn/base.c

Source group: `group-001754-42f204e91c77`
Grouped report: `Docs/researches/groups/group-001754-42f204e91c77_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/vfn/base.c`
- Purpose: generic VFN constructor and subdev skeleton.
- Important symbols/deps: `nvkm_vfn_new_()` allocates the object, computes private/user BAR offsets, optionally registers an interrupt tree, and exposes `nvkm_uvfn_new` as the user object ctor.
- Integration/risk/study notes: VFN is mostly a mapping/interrupt wrapper; correctness depends on the per-chip `user.addr/size` and interrupt description tables.
