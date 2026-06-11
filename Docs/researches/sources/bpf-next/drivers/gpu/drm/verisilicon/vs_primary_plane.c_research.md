# Research: sources/bpf-next/drivers/gpu/drm/verisilicon/vs_primary_plane.c

Source group: `group-001822-e0fdd4cfdda7`
Grouped report: `Docs/researches/groups/group-001822-e0fdd4cfdda7_research.md`

## `sources/bpf-next/drivers/gpu/drm/verisilicon/vs_primary_plane.c`
- Purpose: implements the sole visible scanout plane for the Verisilicon driver.
- Important symbols: `vs_primary_plane_atomic_check()`, `..._atomic_enable()`, `..._atomic_disable()`, `..._atomic_update()`, and `vs_primary_plane_init()`.
- Dependencies/integration: uses `vs_plane` format helpers, regmap writes to `vs_primary_plane_regs.h`, and hooks into DRM atomic plane helper infrastructure.
- Integration behavior: update programs format/swizzle, DMA address, stride, destination rectangle, plane size, disables blending, then sets a commit bit; plane init exposes formats from `dc->identity.formats`.
- Risks/study notes: `vs_primary_plane_atomic_disable()` sets `VSDC_FB_CONFIG_EX_FB_EN` instead of clearing it, which looks suspicious in a disable path; if intentional, it is poorly named, and if not, it is a likely bug.
