# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/ltc/base.c

Source group: `group-001752-9f26a4227bd3`
Grouped report: `Docs/researches/groups/group-001752-9f26a4227bd3_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/ltc/base.c`
Purpose/role: common LTC control layer for tag clearing, ZBC programming, invalidate/flush, and subdev lifecycle glue. Important symbols: `nvkm_ltc_tags_clear()`, `nvkm_ltc_zbc_{color,depth,stencil}_get()`, `nvkm_ltc_{invalidate,flush}`, `nvkm_ltc_new_()`, and the `nvkm_subdev_func` wrapper. Dependencies: `priv.h`, `core/memory.h`, mutex-protected `ltc->func` callbacks. Risks/study notes: assumes backend provides valid `cbc_*` and ZBC hooks; `BUG_ON` in tag clear enforces strict tag bounds; init replays cached ZBC state into hardware.
