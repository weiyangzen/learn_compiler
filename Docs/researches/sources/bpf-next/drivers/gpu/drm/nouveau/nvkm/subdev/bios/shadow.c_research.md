# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/bios/shadow.c

Source group: `group-001746-78524ac5f733`
Grouped report: `Docs/researches/groups/group-001746-78524ac5f733_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/bios/shadow.c`
Purpose: chooses and loads the “best” BIOS image from multiple possible sources. Important symbols: `struct shadow`, `shadow_fetch()`, `shadow_image()`, `shadow_method()`, firmware fallback backend, `nvbios_shadow()`. Dependencies/integration: orchestrates all `nvbios_source` backends, ROM image parsing, checksum scoring, user override via `NvBios`, and final buffer ownership for `nvkm_bios_new()`. Risks/study: scoring policy is subtle and backend flags materially affect selection; memory ownership is transferred by swapping `bios->data` out after each probe.
