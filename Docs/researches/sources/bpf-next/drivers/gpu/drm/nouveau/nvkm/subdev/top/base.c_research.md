# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/top/base.c

Source group: `group-001754-42f204e91c77`
Grouped report: `Docs/researches/groups/group-001754-42f204e91c77_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/top/base.c`
- Purpose: generic topology-device list management and lookup helpers.
- Important symbols/deps: `nvkm_top_device_new()`, `nvkm_top_addr/reset/intr_mask/fault_id/fault()`, `nvkm_top_parse()`, `nvkm_top_new_()`.
- Integration/risk/study notes: parsers populate `top->device`; consumers query addresses/reset bits/fault mappings later. `nvkm_top_parse()` is lazy and idempotent if the list is already populated.
