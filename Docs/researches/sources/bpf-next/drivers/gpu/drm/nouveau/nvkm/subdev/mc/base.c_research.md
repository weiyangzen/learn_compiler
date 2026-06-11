# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/mc/base.c

Source group: `group-001752-9f26a4227bd3`
Grouped report: `Docs/researches/groups/group-001752-9f26a4227bd3_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/mc/base.c`
Purpose/role: common MC control layer for subdevice interrupt masking and engine reset/enable/disable operations. Important symbols: `nvkm_mc_{intr_mask,reset,disable,enable,enabled}`, `nvkm_mc_reset_mask()`, `nvkm_mc_new_()`, and base subdev init/dtor. Dependencies: `priv.h`, `core/option.h`, `subdev/top.h`, generic interrupt framework (`nvkm_intr_add`, block/allow). Risks/study notes: reset mask resolution first consults `nvkm_top_reset()` then static tables; behavior depends on accurate `nvkm_mc_map` tables and optional `noauto` flags.
