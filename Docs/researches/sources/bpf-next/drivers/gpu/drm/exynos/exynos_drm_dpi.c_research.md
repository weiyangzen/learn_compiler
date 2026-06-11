# Research: sources/bpf-next/drivers/gpu/drm/exynos/exynos_drm_dpi.c

Source group: `group-001639-a26d435c5694`
Grouped report: `Docs/researches/groups/group-001639-a26d435c5694_research.md`

## `sources/bpf-next/drivers/gpu/drm/exynos/exynos_drm_dpi.c`
- Simple parallel-output encoder/connector driver: discovers either fixed DT timings or a remote `drm_panel`, exposes a `DRM_MODE_CONNECTOR_DPI` connector, and powers the panel on/off in encoder enable/disable hooks.
- Key pieces are `struct exynos_dpi`, `exynos_dpi_parse_dt()`, `exynos_dpi_get_modes()`, `exynos_dpi_bind()`, and the DT port constants with `FIMD_PORT_RGB`; `display-timings` override panel-reported modes.
- Risks/study notes: `mode_set` is intentionally empty, so programming is expected elsewhere; `exynos_dpi_probe()` returns `NULL` on DT-parse failure rather than an error pointer; connector polling is set to `DRM_CONNECTOR_POLL_HPD` even though detect always returns connected.
