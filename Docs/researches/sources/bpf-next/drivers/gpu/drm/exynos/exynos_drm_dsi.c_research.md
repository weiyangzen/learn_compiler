# Research: sources/bpf-next/drivers/gpu/drm/exynos/exynos_drm_dsi.c

Source group: `group-001639-a26d435c5694`
Grouped report: `Docs/researches/groups/group-001639-a26d435c5694_research.md`

## `sources/bpf-next/drivers/gpu/drm/exynos/exynos_drm_dsi.c`
- Exynos glue around the generic Samsung DSIM block: creates a DRM encoder, registers/unregisters the MIPI DSI host through the component framework, forwards TE IRQs to the attached Exynos CRTC, and updates LCD command/video mode state.
- Key symbols are `struct exynos_dsi`, `exynos_dsi_te_irq_handler()`, `exynos_dsi_host_attach()`, `exynos_dsi_bind()`, and the `exynos_dsi_of_match[]` table that selects `samsung_dsim_plat_data` variants per SoC.
- Risks/study notes: `drm_bridge_attach()` return value is ignored; `exynos_dsi_host_attach()` dereferences `exynos_drm_crtc_get_by_type(...)->i80_mode` without checking `IS_ERR`; read this file with `exynos_drm_crtc_te_handler()` and DSIM core behavior to understand command-mode page-flip timing.
