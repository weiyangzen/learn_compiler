# Research: sources/bpf-next/drivers/gpu/drm/sysfb/drm_sysfb_modeset.c

Source group: `group-001808-1d45dafe31c4`
Grouped report: `Docs/researches/groups/group-001808-1d45dafe31c4_research.md`

## `sources/bpf-next/drivers/gpu/drm/sysfb/drm_sysfb_modeset.c`
Purpose: shared modesetting implementation for sysfb frontends, including fixed-mode generation, format-list construction, shadow-plane access, blit/conversion, damage handling, and CRTC state management.

- Important symbols: `drm_sysfb_mode()` creates a 60 Hz fixed mode with 96-DPI fallback sizing; `drm_sysfb_build_fourcc_list()` normalizes native formats and appends emulated `XRGB8888`; `drm_sysfb_plane_helper_begin_fb_access()/atomic_check()/atomic_update()/atomic_disable()` handle shadow-buffer setup, conversion choice, damage-based blits into firmware scanout, and black fill on disable; CRTC helpers validate fixed mode and gamma-LUT length.
- Dependencies: DRM atomic/shadow-plane helpers, DRM format-conversion helpers, EDID helpers, `iosys_map`.
- Integration role: this is the core reusable implementation that makes `corebootdrm`, `efidrm`, `ofdrm`, `simpledrm`, and `vesadrm` small wrappers.
- Risks/study notes: conversion support is intentionally narrow, mostly centered on `XRGB8888` as the emulated source; if no blit path exists, atomic begin fails; damage clips are applied against `plane_state->dst`, so fixed-mode, non-scaling assumptions are built in.
