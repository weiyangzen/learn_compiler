# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/gpio/priv.h

Source group: `group-001749-eb34180b9fc6`
Grouped report: `Docs/researches/groups/group-001749-eb34180b9fc6_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/gpio/priv.h`
- Purpose: private GPIO ABI.
- Important symbols: `struct nvkm_gpio_func` defines interrupt, drive, sense, and optional reset hooks; exports shared helper declarations for NV50/G94/GF119 implementations.
- Dependencies/integration: central contract used by `base.c` and all backend files.
- Risks/study notes: hook semantics are low-level and lightly documented.
