# Research: sources/bpf-next/drivers/gpu/drm/sysfb/simpledrm.c

Source group: `group-001808-1d45dafe31c4`
Grouped report: `Docs/researches/groups/group-001808-1d45dafe31c4_research.md`

## `sources/bpf-next/drivers/gpu/drm/sysfb/simpledrm.c`
Purpose: generic DRM driver for `simple-framebuffer` nodes or platform data, with extra logic to keep firmware-enabled clocks, regulators, and power domains active.

- Important symbols: parsing helpers for OF/platform-data width/height/stride/format and optional reserved-memory; `simpledrm_device_init_clocks()`, `_init_regulators()`, and `_attach_genpd()` preserve boot firmware dependencies for the display engine; `simpledrm_device_create()` validates framebuffer settings, acquires memory via reserved RAM or MMIO resource, maps it, then builds the standard fixed KMS pipeline.
- Dependencies: sysfb helpers, OF clk/regulator/genpd APIs, reserved memory, simplefb platform data, DRM shmem/fbdev helpers.
- Integration role: the generic fallback DRM frontend for device-tree-described preinitialized framebuffers.
- Risks/study notes: support code is intentionally best-effort except for `-EPROBE_DEFER`; reserved-memory `memory-region` takes precedence over `reg`; panel physical size is optional and only influences generated mode dimensions.
