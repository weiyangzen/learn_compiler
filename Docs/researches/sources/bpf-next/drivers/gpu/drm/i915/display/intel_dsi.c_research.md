# Research: sources/bpf-next/drivers/gpu/drm/i915/display/intel_dsi.c

Source group: `group-001660-9006aae18530`
Grouped report: `Docs/researches/groups/group-001660-9006aae18530_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_dsi.c`
Provides small generic DSI helpers: panel power-cycle waiting, shutdown hook, bitrate/TLPX calculations, mode enumeration/validation, host bootstrap, and panel orientation selection. It depends on DRM MIPI DSI helpers and panel helpers; integration role is common support shared by DSI transport-specific code. Risks are modest but include fallback assumptions (`bpp < 0` coerced to 16, host/device objects created without full driver-model registration) and reliance on fixed-mode panel validation.
