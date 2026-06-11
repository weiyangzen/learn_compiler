# Research: sources/bpf-next/drivers/gpu/drm/loongson/lsdc_crtc.c

Source group: `group-001703-b02815f48ded`
Grouped report: `Docs/researches/groups/group-001703-b02815f48ded_research.md`

## `sources/bpf-next/drivers/gpu/drm/loongson/lsdc_crtc.c`
Purpose: CRTC implementation for Loongson, including per-chip hardware op tables, mode programming, vblank enable/disable, scanout position, hardware resets, PLL parameter integration, debugfs register views, and DRM atomic callbacks. Important symbols are the `lsdc_crtc_hw_ops` tables, `lsdc_crtc_mode_valid`, `lsdc_pixpll_atomic_check`, `lsdc_crtc_mode_set_nofb`, and the `ls7a1000_crtc_init` / `ls7a2000_crtc_init` entrypoints. Risks/study notes: this file is the heart of the KMS path and carries chip quirks such as anchored-CRTC recovery and optional hardware vblank counters; it is the best place to study how register ops, PLL state, and DRM atomic state join up.
