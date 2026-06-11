# Research: sources/bpf-next/drivers/gpu/drm/radeon/radeon_legacy_crtc.c

Source group: `group-001790-a3a92a7bc2b6`
Grouped report: `Docs/researches/groups/group-001790-a3a92a7bc2b6_research.md`

## `sources/bpf-next/drivers/gpu/drm/radeon/radeon_legacy_crtc.c`
- Purpose: legacy pre-Atom CRTC programming path: timing registers, PLL programming, framebuffer base/pitch programming, RMX scaling/centering, DPMS, and helper hooks.
- Important symbols/configuration: `radeon_crtc_do_set_base` pins scanout BOs in VRAM and computes tiled/linear offsets; `radeon_set_crtc_timing` and `radeon_set_pll` program legacy display and PLL registers, with TV/LVDS special cases; `radeon_legacy_rmx_mode_set` implements `RMX_FULL/CENTER/ASPECT/OFF`; helper table `legacy_helper_funcs` wires into DRM modeset.
- Dependencies/integration/risk notes: deeply register-level and family-conditional (`R300`, `RS4xx`, mobility, single-vs-dual CRTC). It depends on framebuffer format metadata, BO pinning, TV helpers, encoder state, and PM clock recomputation. Risks are mostly hardware corner cases: 27-bit legacy scanout address limit, tiling-mode-specific address math, PLL lock workarounds, and comments documenting known wedges if CRTCs are reprogrammed independently.
