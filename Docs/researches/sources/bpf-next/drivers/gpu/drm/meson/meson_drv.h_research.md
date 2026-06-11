# Research: sources/bpf-next/drivers/gpu/drm/meson/meson_drv.h

Source group: `group-001706-77d24c7fa759`
Grouped report: `Docs/researches/groups/group-001706-77d24c7fa759_research.md`

## `sources/bpf-next/drivers/gpu/drm/meson/meson_drv.h`
Purpose: private shared state definition for the Meson DRM driver family. Important symbols: `enum vpu_compatible`, encoder IDs, `struct meson_drm_match_data`, per-SoC limits, and the large `struct meson_drm` holding IO resources, canvas IDs, DRM objects, encoder slots, staged VIU state, VENC flags, RDMA state, and AFBCD ops. Dependencies: Linux device/OF/regmap types and other Meson modules that fill or consume the cached fields. Integration role: this is the cross-module ABI for Meson internals; most subdrivers write into its cached state and `meson_crtc_irq()` later commits it. Risks/study notes: the VIU sub-struct is effectively a software shadow register bank, so correctness depends on every producer filling it consistently before vblank-driven commit.
