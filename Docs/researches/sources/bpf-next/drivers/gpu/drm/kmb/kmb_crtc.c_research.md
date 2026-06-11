# Research: sources/bpf-next/drivers/gpu/drm/kmb/kmb_crtc.c

Source group: `group-001702-f06d6836f067`
Grouped report: `Docs/researches/groups/group-001702-f06d6836f067_research.md`

## `sources/bpf-next/drivers/gpu/drm/kmb/kmb_crtc.c`
Purpose: CRTC implementation for the KeemBay LCD controller. Key symbols: vblank control in `kmb_crtc_enable_vblank()`/`disable_vblank()`, mode programming in `kmb_crtc_set_mode()`, atomic enable/disable/begin/flush hooks, and `kmb_crtc_mode_valid()` constraints. Dependencies: LCD register helpers from `kmb_drv.h`, DSI programming via `kmb_dsi_mode_set()`, DRM atomic/vblank helpers. Integration role: owns timing-generator setup, LCD clock enable/disable, event arming, and primary-plane attachment via `kmb_setup_crtc()`. Risks/study notes: timing values in `kmb_crtc_set_mode()` are mostly hardcoded instead of derived from `mode`; `mode_valid()` compares using `< KMB_CRTC_MAX_*`, so only 1920x1080-ish modes appear acceptable and the debug text says “less than max,” which suggests naming/logic confusion.
