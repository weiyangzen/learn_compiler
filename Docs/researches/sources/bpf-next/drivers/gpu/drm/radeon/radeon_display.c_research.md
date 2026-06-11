# Research: sources/bpf-next/drivers/gpu/drm/radeon/radeon_display.c

Source group: `group-001789-86fc15e1991e`
Grouped report: `Docs/researches/groups/group-001789-86fc15e1991e_research.md`

## `sources/bpf-next/drivers/gpu/drm/radeon/radeon_display.c`
- Purpose: KMS display pipeline support: LUT/gamma programming, CRTC/pageflip handling, framebuffer creation, PLL computation, mode-config property creation, display connector setup, AFMT audio block setup, scanout position queries, and modeset init/fini.
- Important symbols/configuration: LUT loaders `legacy_crtc_load_lut()`, `avivo_crtc_load_lut()`, `dce4_crtc_load_lut()`, `dce5_crtc_load_lut()`; pageflip path `radeon_crtc_page_flip_target()`, `radeon_flip_work_func()`, `radeon_crtc_handle_flip()/handle_vblank()`; PLL calculators `radeon_compute_pll_avivo()` and `radeon_compute_pll_legacy()`; mode helpers `radeon_modeset_init()/fini()`, `radeon_crtc_scaling_mode_fixup()`, `radeon_get_crtc_scanoutpos()`. Module params used include `radeon_use_pflipirq` and `radeon_disp_priority`.
- Dependencies: DRM CRTC/framebuffer/property helpers, runtime PM, EDID, Radeon connector/encoder objects, ASIC-family macros, MMIO register programming, and Radeon-specific display/ATOM helpers.
- Integration role: This is the display-side counterpart to `radeon_device.c`: after device bring-up, it constructs CRTCs/connectors/encoders, exposes user-facing properties, handles scanout timing and page flips, and provides framebuffer objects for KMS/fbdev paths.
- Risks: Pageflip completion differs by hardware generation and may use IRQs or vblank polling; comments explicitly call out residual races on pre-AVIVO hardware. PLL search code is policy-heavy and family/flag dependent. `radeon_modeset_init()` ignores the return value of `radeon_pm_late_init()` and returns `0` unconditionally, which is worth checking if debugging late-PM failures.
- Study notes: Separate the file mentally into three areas: CRTC/LUT/pageflip flow, clock/PLL math, and display topology/modeset setup. The pageflip state machine hinges on `flip_status`, `flip_work`, vblank refs, and per-CRTC workqueues.
