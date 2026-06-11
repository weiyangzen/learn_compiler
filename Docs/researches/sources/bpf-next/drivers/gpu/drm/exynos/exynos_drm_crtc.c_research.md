# Research: sources/bpf-next/drivers/gpu/drm/exynos/exynos_drm_crtc.c

Source group: `group-001639-a26d435c5694`
Grouped report: `Docs/researches/groups/group-001639-a26d435c5694_research.md`

## `sources/bpf-next/drivers/gpu/drm/exynos/exynos_drm_crtc.c`
- Generic Exynos CRTC glue layer: wires `drm_crtc_funcs`/`drm_crtc_helper_funcs` to per-controller callbacks in `struct exynos_drm_crtc_ops`, manages atomic enable/disable/check/begin/flush, vblank hooks, and type-based lookup for encoder routing.
- Key symbols are `exynos_drm_crtc_create()`, `exynos_drm_crtc_get_by_type()`, `exynos_drm_set_possible_crtcs()`, `exynos_crtc_handle_event()`, and `exynos_drm_crtc_te_handler()`; integration depends on `to_exynos_crtc()` and backend-specific `ops` supplied by controllers like FIMD.
- Risks/study notes: disable path manually sends pending vblank events only when `!crtc->state->active`; `exynos_crtc_handle_event()` assumes `drm_crtc_vblank_get()` succeeds and warns otherwise; on CRTC init failure it explicitly destroys the primary plane, so follow ownership expectations in plane creation code.
