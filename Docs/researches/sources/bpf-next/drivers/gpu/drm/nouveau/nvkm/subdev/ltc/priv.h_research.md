# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/ltc/priv.h

Source group: `group-001752-9f26a4227bd3`
Grouped report: `Docs/researches/groups/group-001752-9f26a4227bd3_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/ltc/priv.h`
Purpose/role: private LTC interface and cross-generation helper declarations. Important symbols: `struct nvkm_ltc_func` (oneinit/init/intr/CBC/ZBC/flush hooks), exported helper prototypes, interrupt-name table. Dependencies: public `subdev/ltc.h`, `core/enum.h`. Risks/study notes: backend composition is heavily mix-and-match; this header shows exactly which helpers are intended for reuse.
