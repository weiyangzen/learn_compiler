# Research: sources/bpf-next/drivers/gpu/drm/renesas/rcar-du/rcar_du_kms.h

Source group: `group-001799-528ca70de204`
Grouped report: `Docs/researches/groups/group-001799-528ca70de204_research.md`

## `sources/bpf-next/drivers/gpu/drm/renesas/rcar-du/rcar_du_kms.h`
- Purpose: declarations for KMS init, dumb-buffer creation, GEM SG import, and the DU pixel-format descriptor.
- Important symbols/configuration: `struct rcar_du_format_info` carries DRM fourcc, V4L2 code, bytes-per-pixel, plane count, subsampling, and register encodings (`pnmr`, `edf`).
- Dependencies/integration: consumed heavily by plane setup/check logic and framebuffer creation.
- Risks: for Gen3-only formats, `pnmr`/`edf` may be zero by design; callers must already branch by hardware generation.
- Study notes: compact schema header; use it with `rcar_du_format_infos[]` in `rcar_du_kms.c`.
