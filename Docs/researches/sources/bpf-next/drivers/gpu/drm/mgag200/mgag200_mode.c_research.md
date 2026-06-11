# Research: sources/bpf-next/drivers/gpu/drm/mgag200/mgag200_mode.c

Source group: `group-001708-087b062aec4f`
Grouped report: `Docs/researches/groups/group-001708-087b062aec4f_research.md`

## `sources/bpf-next/drivers/gpu/drm/mgag200/mgag200_mode.c`
Purpose: shared modeset, gamma, plane, CRTC, damage-copy, and mode-config implementation for mgag200. Important symbols: gamma loaders/fillers, `mgag200_set_startadd()/set_offset()/set_format_regs()/set_mode_regs()`, plane helper funcs, CRTC helper funcs, custom atomic commit tail lock, bandwidth validation, and `mgag200_mode_config_init()`. Dependencies/integration: ties together DRM atomic helpers, shadow-plane damage handling, DDC/connector code, per-chip PLL callbacks in `mdev->funcs`, and device-info limits/bandwidth flags. Risks/study notes: display enable/disable still busy-waits on vblank/engine idle; gamma only supports the visible RGB formats; framebuffer contents are always copied into VRAM offset 0; start-address handling is constrained by hardware encoding and `bug_no_startadd`.
