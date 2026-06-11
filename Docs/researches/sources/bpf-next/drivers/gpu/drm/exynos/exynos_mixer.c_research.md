# Research: sources/bpf-next/drivers/gpu/drm/exynos/exynos_mixer.c

Source group: `group-001640-066a975c778d`
Grouped report: `Docs/researches/groups/group-001640-066a975c778d_research.md`

## `sources/bpf-next/drivers/gpu/drm/exynos/exynos_mixer.c`
- Purpose: Exynos mixer/VP display backend for HDMI output, combining DRM planes into mixer registers and optionally using the VP block for NV12/NV21 video planes with scaling.
- Important symbols/config: `mixer_context` tracks CRTC, three planes, MMIO, clocks, flags, and variant version; `plane_configs[]` defines two graphics planes and one VP/video plane with different capability sets; `mixer_crtc_ops` implements atomic enable/disable/begin/flush, vblank, plane update/disable, and mode validation/fixup.
- Hardware programming: `mixer_graph_buffer()` handles RGB planes, format mapping, scaling-doubling flags, blending, and DMA base; `vp_video_buffer()` handles NV12/NV21, tiling, interlace address layout, source/destination geometry, and ratio registers; `mixer_commit()` programs scan mode and RGB CSC for HDMI.
- Dependencies/integration: creates the Exynos HDMI-type CRTC, registers DMA, uses runtime PM and IRQ-driven vblank, and coordinates with HDMI through `exynos_drm_pipe_clk_enable()`; relies on `regs-mixer.h` and `regs-vp.h`.
- Risks/study notes: mode validation/fixup is largely hardcoded to legacy HDMI timings for older mixer versions; sync handling depends on shadow-register state and can timeout; bind failure paths do not visibly unwind already-created planes; the VP plane exists only when variant data sets `is_vp_enabled`.
