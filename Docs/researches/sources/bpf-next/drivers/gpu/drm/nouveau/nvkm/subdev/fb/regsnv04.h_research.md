# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/fb/regsnv04.h

Source group: `group-001749-eb34180b9fc6`
Grouped report: `Docs/researches/groups/group-001749-eb34180b9fc6_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/fb/regsnv04.h`
- Purpose: register/bitfield definitions for legacy NV04 framebuffer boot/config registers.
- Important symbols: `NV04_PFB_BOOT_0`, `NV04_PFB_CFG0`, plus RAM amount/type/width/UMA bit encodings.
- Dependencies/integration: header-only constants for older FB codepaths.
- Risks/study notes: no logic here; correctness depends on callers interpreting the legacy encodings consistently.
